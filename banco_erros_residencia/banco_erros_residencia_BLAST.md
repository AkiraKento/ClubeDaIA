# 🚀 Banco de Erros de Questões de Residência (Revisado v2)
## Arquitetura B.L.A.S.T. — Obsidian + Gemini CLI + Anki

> **Mudança arquitetural principal vs. v1:** o pipeline `OCR Plugin → LLM` foi substituído por **Gemini Vision em chamada única** (imagem → JSON estruturado). Isso elimina a dependência de `confidence` que o Obsidian OCR não expõe e reduz a latência de 2 calls para 1.

---

## Visão Geral

Sistema que transforma **fotos de questões de residência** em **flashcards Anki categorizados**, com o agente Gemini CLI rodando dentro do Obsidian. A orquestração usa **CustomJS / Templater user scripts** (não Terminal Plugin), porque precisa de acesso à API `app.vault`.

---

## 📂 Estrutura do Cofre

```
📁 Vault/
├── 📁 _inbox/                    # Fotos das questões (.jpg/.png)
├── 📁 _cards/                    # Notas Obsidian (pré-Anki)
│   ├── 📁 Clinica_Medica/        # Nomes normalizados (sem acento)
│   ├── 📁 Cirurgia/
│   ├── 📁 Ginecologia_Obstetricia/
│   ├── 📁 Preventiva/
│   └── 📁 Pediatria/
├── 📁 _assets/                   # Imagens permanentes referenciadas pelos cards
├── 📁 _templates/
│   └── card_template.md
├── 📁 _archive/                  # Imagens processadas (cópia, não move)
├── 📁 architecture/              # SOPs (Layer 1)
│   ├── sop_fetch_cards.md
│   ├── sop_categorization.md
│   ├── sop_export_anki.md
│   └── sop_health_check.md
├── 📁 tools/                     # Scripts JS (Layer 3)
│   ├── orchestrator.js
│   ├── gemini_vision.js
│   ├── anki_export.js
│   ├── health_check.js
│   └── dedup.js
├── 📁 .tmp/                      # Intermediários (hash de dedup, logs)
│   └── processed.json
├── .env                          # GEMINI_API_KEY, ANKI_CONNECT_URL
├── gemini.md                     # Project Constitution
├── task_plan.md
├── findings.md
└── progress.md
```

---

## 🏗️ Phase 1 — B: Blueprint

### North Star
Transformar qualquer foto de questão de residência (com ou sem resolução) em flashcard Anki categorizado por grande área, tema e subtema — **sem atrito manual** e **com idempotência** (rodar 2x não duplica cards).

### Data Schema (`gemini.md`)

```jsonc
// INPUT
{
  "image_path": "_inbox/questao_2024_123.jpg",
  "image_sha256": "abc123...",    // dedup key
  "source_hint": "string | null"  // opcional, vindo do nome do arquivo
}

// PROCESSED — Saída única do Gemini Vision
{
  "question_stem": "string",
  "alternatives": [
    {"letter": "A", "text": "string"},
    {"letter": "B", "text": "string"},
    {"letter": "C", "text": "string"},
    {"letter": "D", "text": "string"},
    {"letter": "E", "text": "string"}
  ],
  "correct_answer": "A | B | C | D | E | null",
  "resolution_comment": "string | null",
  "has_clinical_image": "boolean",   // ECG, raio-X, exame visual
  "clinical_image_description": "string | null",
  "classification": {
    "grande_area": "Clinica Medica | Cirurgia | Ginecologia Obstetricia | Preventiva | Pediatria",
    "tema": "string",
    "subtema": ["string"]   // 1 a 5 itens
  },
  "source": "string | null",
  "difficulty": "Facil | Medio | Dificil | null",
  "extraction_confidence": "float (0-1)",  // self-report do Gemini
  "status": "ready | review_needed | draft_no_answer"
}

// OUTPUT (Anki)
{
  "note_path": "_cards/{grande_area}/{tema}_{sha256_short}.md",
  "anki_deck": "Residencia::{grande_area}::{tema}",
  "anki_tags": ["residencia", "{grande_area}", "{tema}", ...subtemas]
}
```

### Behavioral Rules
- **Idempotência:** dedup por `image_sha256`. Hash existente em `.tmp/processed.json` → skip.
- Confiança Gemini < 0.70 → `status: review_needed`, **não exporta** ao Anki.
- `correct_answer == null` → `status: draft_no_answer`, **não exporta**.
- `has_clinical_image == true` → copiar imagem original para `_assets/` e referenciar no card.
- Deck names **normalizados** (sem acento, espaços → `_`) para evitar bugs do AnkiConnect.
- Imagens são **copiadas** (não movidas) para `_archive/` para preservar referência no card.
- Rate limit Gemini: 1s entre chamadas; retry exponencial (2s, 4s, 8s) em 429/5xx.

---

## ⚡ Phase 2 — L: Link

### Stack de Plugins (Atualizada)

| Plugin | Função | Justificativa |
|--------|--------|---------------|
| **CustomJS** | Executar `tools/*.js` com acesso à `app.vault` | Substitui o "Terminal Plugin" que **não** tem essa API |
| **Templater** | Aplicar `card_template.md` com substituição imediata | `tp.user.payload()` injeta dados do orchestrator |
| **obsidian_to_anki** | Exportar bloco `START/END` para AnkiConnect | Plugin maduro e estável |
| **Shell Commands** | (Opcional) chamar `gemini` CLI externo | Só se preferir CLI a SDK Node |
| **Dataview** | (Opcional) painel de status (cards ready / review / draft) | UX |

> **Removido da v1:** Obsidian OCR Plugin, Text Extractor, Terminal Plugin — não fornecem as APIs assumidas.

### Health Check (`tools/health_check.js`)

```javascript
// Roda antes de /fetch_cards. Falhar aqui = abortar.
module.exports = async function healthCheck(app) {
  const checks = [];

  // 1. AnkiConnect
  try {
    const r = await fetch('http://localhost:8765', {
      method: 'POST',
      body: JSON.stringify({ action: 'version', version: 6 })
    });
    const j = await r.json();
    checks.push({ name: 'AnkiConnect', ok: j.result >= 6 });
  } catch (e) {
    checks.push({ name: 'AnkiConnect', ok: false, err: e.message });
  }

  // 2. Gemini API
  const key = process.env.GEMINI_API_KEY;
  checks.push({ name: 'GEMINI_API_KEY', ok: !!key });

  // 3. Pastas obrigatórias
  for (const p of ['_inbox', '_cards', '_archive', '_assets', '_templates', '.tmp']) {
    const f = app.vault.getAbstractFileByPath(p);
    if (!f) await app.vault.createFolder(p);
    checks.push({ name: `folder:${p}`, ok: true });
  }

  return checks;
};
```

---

## ⚙️ Phase 3 — A: Architect

### Layer 1 — SOP: `sop_fetch_cards.md`

```markdown
# SOP: /fetch_cards

## Objetivo
Processar todas as imagens em `_inbox/` e exportar flashcards ao Anki, com idempotência.

## Pré-condições
- `health_check.js` retorna todos os checks `ok: true`.
- `.env` carregado com `GEMINI_API_KEY`.

## Passos
1. Carregar `.tmp/processed.json` (mapa sha256 → note_path).
2. Listar arquivos `.jpg|.jpeg|.png` em `_inbox/`.
3. Para cada imagem:
   a. Calcular SHA-256.
   b. Se hash existe em processed.json → SKIP + log.
   c. Chamar `gemini_vision.extract(image)` → payload JSON.
   d. Validar payload contra schema (campos obrigatórios).
   e. Se `extraction_confidence < 0.70` → status=review_needed, salvar mas NÃO exportar.
   f. Se `correct_answer == null` → status=draft_no_answer, salvar mas NÃO exportar.
   g. Renderizar `card_template.md` via Templater com payload.
   h. Salvar em `_cards/{grande_area_normalizado}/{tema}_{sha_short}.md`.
   i. Se `has_clinical_image` → copiar imagem para `_assets/`.
   j. Copiar imagem original para `_archive/` (preservar para auditoria).
   k. Registrar hash em `.tmp/processed.json`.
   l. Se status=ready → chamar `anki_export(note)`.
   m. Throttle: aguardar 1000ms antes da próxima imagem.
4. Resumo: criados / review / draft / skipped / erros.

## Tratamento de erros
- 429/5xx do Gemini → retry exponencial (2s, 4s, 8s). Após 3 falhas → log + próximo.
- Falha de Templater → salvar payload em `.tmp/failed/{sha}.json` para retry manual.
- Falha de AnkiConnect → marcar card com `anki_export: pending`, retentar no próximo run.
```

### Layer 1 — SOP: `sop_categorization.md`

```markdown
# SOP: Categorização via Gemini Vision

## System Prompt (enviado ao Gemini junto com a imagem)

Você é um especialista em provas de residência médica brasileira (USP, UNIFESP, UNICAMP, ENARE).
Receba a imagem de uma questão e retorne APENAS um JSON válido (sem markdown, sem ```).

Schema obrigatório:
{
  "question_stem": string,
  "alternatives": [{"letter": "A"|..."E", "text": string}],
  "correct_answer": "A"|..."E"|null,
  "resolution_comment": string|null,
  "has_clinical_image": boolean,
  "clinical_image_description": string|null,
  "classification": {
    "grande_area": "Clinica Medica"|"Cirurgia"|"Ginecologia Obstetricia"|"Preventiva"|"Pediatria",
    "tema": string,
    "subtema": [string]  // 1 a 5 itens
  },
  "source": string|null,
  "difficulty": "Facil"|"Medio"|"Dificil"|null,
  "extraction_confidence": float entre 0 e 1
}

## Regras
- grande_area SEM acento (matches normalizado para Anki deck).
- subtema: nomes de doenças/síndromes/conceitos. Mínimo 1, máximo 5.
- Se a foto contém ECG, raio-X, TC, US → has_clinical_image=true e descreva em clinical_image_description.
- Se não conseguir extrair com clareza → extraction_confidence < 0.70 e preencha o que conseguir.
- correct_answer só preenche se houver gabarito EXPLÍCITO na imagem.

## Taxonomia tema → grande_area
- Cardiologia, Nefrologia, Infectologia, Pneumologia, Endocrinologia, Hematologia, Reumatologia, Neurologia, Gastroenterologia → Clinica Medica
- Cirurgia Aparelho Digestivo, Trauma, Vascular, Torácica, Cabeça e Pescoço → Cirurgia
- Pré-natal, Parto, Puerpério, Ginecologia Oncológica, Endocrinologia Ginecológica → Ginecologia Obstetricia
- SUS, Epidemiologia, Vigilância, Saúde Coletiva, Bioestatística → Preventiva
- Neonatologia, Pediatria Geral, Pneumologia Pediátrica, Cardiologia Pediátrica → Pediatria
```

### Layer 2 — Navigation: `tools/orchestrator.js`

```javascript
// orchestrator.js — Chamado via CustomJS (comando /fetch_cards)
// Acesso pleno à API do Obsidian (app.vault, app.commands, Notice).

const { extractFromImage } = require('./gemini_vision');
const { exportToAnki } = require('./anki_export');
const { healthCheck } = require('./health_check');
const { computeSha256, loadProcessed, markProcessed } = require('./dedup');
const { normalize } = require('./utils');

async function fetchCards(app) {
  // Phase L — verificar saúde antes de tudo
  const checks = await healthCheck(app);
  if (checks.some(c => !c.ok)) {
    new Notice(`❌ Health check falhou: ${checks.filter(c=>!c.ok).map(c=>c.name).join(', ')}`);
    return;
  }

  const inbox = app.vault.getAbstractFileByPath('_inbox');
  const images = inbox.children.filter(f =>
    ['jpg','jpeg','png'].includes(f.extension?.toLowerCase())
  );

  const processed = await loadProcessed(app);
  const results = { created: 0, review: 0, draft: 0, skipped: 0, errors: 0 };

  for (const image of images) {
    try {
      const sha = await computeSha256(app, image);

      if (processed[sha]) {
        results.skipped++;
        continue;
      }

      // Throttle (1s entre chamadas Gemini)
      await new Promise(r => setTimeout(r, 1000));

      const payload = await extractFromImage(app, image.path, sha);

      // Validação
      if (payload.extraction_confidence < 0.70) {
        payload.status = 'review_needed';
      } else if (!payload.correct_answer) {
        payload.status = 'draft_no_answer';
      } else {
        payload.status = 'ready';
      }

      // Render template
      const notePath = await renderCard(app, payload, image, sha);

      // Copia imagem (não move) para preservar link
      await copyToArchive(app, image, sha);
      if (payload.has_clinical_image) {
        await copyToAssets(app, image, sha);
      }

      // Export Anki só se ready
      if (payload.status === 'ready') {
        await exportToAnki(notePath, payload);
        results.created++;
      } else if (payload.status === 'review_needed') {
        results.review++;
      } else {
        results.draft++;
      }

      await markProcessed(app, sha, notePath);

    } catch (e) {
      await logError(app, image.name, e);
      results.errors++;
    }
  }

  new Notice(
    `✅ ${results.created} criados | ⚠️ ${results.review} revisão | ` +
    `📝 ${results.draft} draft | ⏭️ ${results.skipped} skip | ❌ ${results.errors} erros`
  );
}

module.exports = { fetchCards };
```

### Layer 3 — Tool: `tools/gemini_vision.js`

```javascript
// Chamada única: imagem → JSON estruturado
const fs = require('fs').promises;

async function extractFromImage(app, imagePath, sha) {
  const SYSTEM_PROMPT = await fs.readFile('architecture/sop_categorization.md', 'utf8');
  const imageBytes = await app.vault.adapter.readBinary(imagePath);
  const base64 = Buffer.from(imageBytes).toString('base64');

  const body = {
    contents: [{
      parts: [
        { text: SYSTEM_PROMPT },
        { inline_data: { mime_type: 'image/jpeg', data: base64 } }
      ]
    }],
    generationConfig: {
      response_mime_type: 'application/json',
      temperature: 0.1
    }
  };

  let lastErr;
  for (const delay of [0, 2000, 4000, 8000]) {
    if (delay) await new Promise(r => setTimeout(r, delay));
    try {
      const res = await fetch(
        `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent?key=${process.env.GEMINI_API_KEY}`,
        { method: 'POST', headers: {'Content-Type':'application/json'}, body: JSON.stringify(body) }
      );
      if (!res.ok) { lastErr = new Error(`HTTP ${res.status}`); continue; }
      const json = await res.json();
      const text = json.candidates[0].content.parts[0].text;
      return JSON.parse(text);
    } catch (e) { lastErr = e; }
  }
  throw lastErr;
}

module.exports = { extractFromImage };
```

### Layer 3 — Tool: `tools/anki_export.js`

```javascript
async function exportToAnki(notePath, payload) {
  const deck = normalize(`Residencia::${payload.classification.grande_area}::${payload.classification.tema}`);
  const tags = ['residencia',
    normalize(payload.classification.grande_area),
    normalize(payload.classification.tema),
    ...payload.classification.subtema.map(normalize)
  ];

  // Ensure deck exists
  await ankiCall('createDeck', { deck });

  // Build fields
  const front = payload.question_stem + '\n\n' +
    payload.alternatives.map(a => `${a.letter}) ${a.text}`).join('\n');
  const back = `<b>${payload.correct_answer}</b><br>${payload.resolution_comment || ''}`;

  await ankiCall('addNote', {
    note: {
      deckName: deck,
      modelName: 'Basic',
      fields: { Front: front, Back: back },
      tags,
      options: { allowDuplicate: false }
    }
  });
}

async function ankiCall(action, params) {
  const r = await fetch('http://localhost:8765', {
    method: 'POST',
    body: JSON.stringify({ action, version: 6, params })
  });
  const j = await r.json();
  if (j.error) throw new Error(`AnkiConnect: ${j.error}`);
  return j.result;
}

module.exports = { exportToAnki };
```

### Layer 3 — Tool: `tools/dedup.js`

```javascript
const crypto = require('crypto');

async function computeSha256(app, file) {
  const bytes = await app.vault.adapter.readBinary(file.path);
  return crypto.createHash('sha256').update(Buffer.from(bytes)).digest('hex');
}

async function loadProcessed(app) {
  try {
    const txt = await app.vault.adapter.read('.tmp/processed.json');
    return JSON.parse(txt);
  } catch { return {}; }
}

async function markProcessed(app, sha, notePath) {
  const p = await loadProcessed(app);
  p[sha] = { notePath, ts: new Date().toISOString() };
  await app.vault.adapter.write('.tmp/processed.json', JSON.stringify(p, null, 2));
}

module.exports = { computeSha256, loadProcessed, markProcessed };
```

### Layer 3 — Template: `_templates/card_template.md`

```markdown
---
grande_area: <% tp.user.payload().classification.grande_area %>
tema: <% tp.user.payload().classification.tema %>
subtema:
<% tp.user.payload().classification.subtema.map(s => `  - ${s}`).join('\n') %>
source: <% tp.user.payload().source || '' %>
difficulty: <% tp.user.payload().difficulty || '' %>
status: <% tp.user.payload().status %>
sha256: <% tp.user.payload().image_sha256 %>
date: <% tp.date.now("YYYY-MM-DD") %>
anki_deck: Residencia::<% tp.user.payload().classification.grande_area %>::<% tp.user.payload().classification.tema %>
tags: [residencia, <% tp.user.payload().classification.grande_area %>, <% tp.user.payload().classification.tema %>]
---

## Questão

<% tp.user.payload().question_stem %>

<% tp.user.payload().alternatives.map(a => `**${a.letter})** ${a.text}`).join('\n') %>

## Resposta

**Gabarito:** <% tp.user.payload().correct_answer || '_pendente_' %>

## Resolução

<% tp.user.payload().resolution_comment || '_Sem comentário de resolução._' %>

## Subtemas Abordados

<% tp.user.payload().classification.subtema.map(s => `- ${s}`).join('\n') %>

<% tp.user.payload().has_clinical_image ? `## Imagem Clínica\n\n![[_assets/${tp.user.payload().image_sha256}.jpg]]\n\n_${tp.user.payload().clinical_image_description}_` : '' %>

<!-- obsidian_to_anki block -->
START
Basic
Front: <% tp.user.payload().question_stem %>
Back: **<% tp.user.payload().correct_answer %>** — <% tp.user.payload().resolution_comment %>
Tags: residencia <% tp.user.payload().classification.grande_area %> <% tp.user.payload().classification.tema %>
END
```

---

## ✨ Phase 4 — S: Stylize

### Fluxo Visual

```
📸 Foto da Questão
        │
        ▼
📁 _inbox/
        │
        ▼
 [Health Check] ──► falha ──► ❌ Abort
        │ ok
        ▼
 [SHA-256] ──► hash existe? ──► ⏭️ Skip
        │ novo
        ▼
 [Gemini Vision]  (imagem + system_prompt → JSON único)
        │
        ├── confiança < 0.70 ──► 📝 review_needed (não exporta)
        ├── correct_answer null ──► 📝 draft_no_answer (não exporta)
        └── ready
              │
              ▼
        [Templater + payload]
              │
              ▼
        [Copia imagem → _archive/ + _assets/ se clínica]
              │
              ▼
        [AnkiConnect: createDeck + addNote]
              │
              ▼
             🎴 Anki
```

### Estrutura de Decks (Normalizada)

```
Residencia::
  ├── Clinica_Medica::
  │   ├── Cardiologia
  │   ├── Nefrologia
  │   ├── Infectologia
  │   └── ...
  ├── Cirurgia::
  ├── Ginecologia_Obstetricia::
  ├── Preventiva::
  └── Pediatria::
```

---

## 🛰️ Phase 5 — T: Trigger

### Comando `/fetch_cards`
1. Instalar **CustomJS** no Obsidian.
2. Configurar CustomJS para carregar `tools/orchestrator.js`.
3. Criar comando customizado que chama `customJS.orchestrator.fetchCards(app)`.
4. Atalho de teclado: `Ctrl+Shift+F`.

### Pré-Requisitos

| Componente | Versão | Configuração |
|------------|--------|--------------|
| Obsidian | 1.4+ | Community plugins habilitados |
| Anki Desktop | 2.1.55+ | AnkiConnect na porta 8765 |
| CustomJS | Latest | Folder: `tools/` |
| Templater | 1.16+ | `template_folder: _templates/`, user scripts habilitados |
| obsidian_to_anki | 3.x | URL: `http://localhost:8765` |
| Node (sistema) | 18+ | Para fetch nativo no contexto do Obsidian |
| Gemini API Key | — | Em `.env` na raiz do vault |

---

## 🛠️ Self-Annealing (Repair Loop)

1. **Analyze** — Ler `progress.md` + stack trace
2. **Patch** — Corrigir `tools/*.js` ou prompt em `architecture/sop_categorization.md`
3. **Test** — Rodar `/fetch_cards` com 1 imagem em `.tmp/test/`
4. **Update Architecture** — Registrar lição em SOP correspondente

### Erros Comuns e Soluções

| Erro | Causa | Solução |
|------|-------|---------|
| Gemini retorna JSON inválido | Temperature alta / prompt ambíguo | `temperature: 0.1` + `response_mime_type: 'application/json'` |
| 429 Quota exceeded | Sem throttle | Aumentar delay entre calls de 1s para 3s |
| AnkiConnect 403 | Permissão não concedida | Em Anki: Tools → AnkiConnect → adicionar `app://obsidian.md` ao webCorsOriginList |
| Deck com acento quebra | Normalização não aplicada | `normalize()` em todos os deck names |
| Cards duplicados no Anki | `allowDuplicate: true` | Sempre `false` + dedup por SHA |
| Imagem clínica não aparece | Link quebrado após mover | Usar **copy**, não move; resolver via `_assets/` |
| Templater não substitui `<% %>` | User script não habilitado | Habilitar "Enable User System Command Functions" em Templater |

---

## 📊 Checklist de Diferenças vs. v1

| Item | v1 | v2 |
|------|----|-----|
| OCR | Plugin Obsidian OCR (sem confidence) | ❌ removido — Gemini Vision faz tudo |
| LLM | Chamada separada após OCR | ✅ unificada com a extração |
| Runtime JS | Terminal Plugin (sem `app.vault`) | ✅ CustomJS |
| Idempotência | Inexistente | ✅ Hash SHA-256 + `.tmp/processed.json` |
| Imagem clínica | Não previsto | ✅ Pasta `_assets/` + flag no schema |
| Normalização de deck | Manual / ad hoc | ✅ Função `normalize()` obrigatória |
| Rate limit | Ausente | ✅ 1s throttle + retry exponencial |
| Health check | Ausente | ✅ Bloqueia execução se Anki/Gemini off |
| Frontmatter via `tp.frontmatter` | ❌ não funciona em criação | ✅ `tp.user.payload()` |
| Schema `alternatives` ↔ template | Mismatch (array vs A-E) | ✅ array iterado |
| `_archive` (move vs copy) | Move (quebra link da imagem) | ✅ Copy (preserva referência) |
| Constituição | `claude.md` E `gemini.md` (ambíguo) | ✅ só `gemini.md` |

---

*Documento revisado seguindo B.L.A.S.T. + A.N.T. 3-Layer.*
