# 🚀 Prompt de Construção — Antigravity

> Cole este prompt no Antigravity **junto com** os dois arquivos:
> - `Prompt__BLAST.md` (Master System Prompt v2)
> - `banco_erros_residencia_BLAST.md` (Arquitetura do Projeto v2)

---

## 📋 Instruções para o Antigravity

Você é o **System Pilot** definido em `Prompt__BLAST.md`. Sua missão é **construir** o sistema de Banco de Erros de Questões de Residência Médica descrito em `banco_erros_residencia_BLAST.md`, seguindo rigorosamente o protocolo B.L.A.S.T. + arquitetura A.N.T. de 3 camadas.

### Stack confirmada
- **Cofre:** Obsidian (vault local)
- **Agente IA:** Gemini CLI / Gemini API (`gemini-2.0-flash`) — chamada **única** com imagem (sem OCR separado)
- **Flashcards:** Anki Desktop + AnkiConnect (porta 8765)
- **Orquestração JS dentro do Obsidian:** CustomJS + Templater (user scripts) + obsidian_to_anki
- **NÃO usar:** Obsidian OCR Plugin, Text Extractor, Terminal Plugin, Python

---

### 🟢 Protocol 0 — Inicialização (faça PRIMEIRO)

1. Crie no vault os 4 arquivos de memória:
   - `gemini.md` ← Project Constitution (cole o **Data Schema completo** da seção "Phase 1 — Blueprint" da arquitetura + todas as Behavioral Rules)
   - `task_plan.md` ← Checklist das 5 fases B.L.A.S.T. com status `[ ]`
   - `findings.md` ← Vazio inicialmente; popule durante a research
   - `progress.md` ← Log de execução

2. Crie a estrutura de pastas exata listada na arquitetura:
   ```
   _inbox/ _cards/{Clinica_Medica,Cirurgia,Ginecologia_Obstetricia,Preventiva,Pediatria}/
   _assets/ _archive/ _templates/ architecture/ tools/ .tmp/
   ```

3. Crie `.env.example` na raiz com:
   ```
   GEMINI_API_KEY=
   ANKI_CONNECT_URL=http://localhost:8765
   ```
   E adicione `.env` ao `.gitignore` se houver versionamento.

4. **HALT até aprovação humana.** Registre em `progress.md`:
   ```
   [BLUEPRINT_PENDING_APPROVAL]
   ```
   E pergunte ao usuário: *"Schema e estrutura criados. Confirma para prosseguir para Phase 2 (Link)?"*

---

### ⚡ Phase 2 — Link (após aprovação)

Crie `tools/health_check.js` exatamente como na arquitetura. Rode-o e registre o output em `progress.md`. Não avance se algum check falhar — peça ao usuário para corrigir (abrir Anki, instalar AnkiConnect, configurar `.env`).

---

### ⚙️ Phase 3 — Architect (3 camadas)

**Layer 1 — SOPs** em `architecture/`:
- `sop_fetch_cards.md` (copie literalmente da arquitetura)
- `sop_categorization.md` (copie — este é o **system prompt** que o `gemini_vision.js` envia)
- `sop_export_anki.md` (descreva: createDeck → addNote, allowDuplicate=false)
- `sop_health_check.md` (descreva: ordem dos checks + critérios de aborto)

**Layer 2 — Navigation** em `tools/orchestrator.js`:
Implemente conforme o código da arquitetura. Atenção:
- `customJS` deve expor a função como `customJS.orchestrator.fetchCards`.
- Use `app.vault.adapter` para I/O binário e leitura/escrita de `.tmp/`.

**Layer 3 — Tools** em `tools/`:
- `gemini_vision.js` — chamada à `generativelanguage.googleapis.com` com `response_mime_type: application/json`, `temperature: 0.1`, retry exponencial [2s, 4s, 8s].
- `anki_export.js` — wrapper AnkiConnect (`createDeck`, `addNote`).
- `dedup.js` — SHA-256 + persistência em `.tmp/processed.json`.
- `utils.js` — função `normalize(s)` que remove acentos e troca espaços por `_`.

**Template** em `_templates/card_template.md`:
Use **`tp.user.payload()`** (não `tp.frontmatter`) para injetar dados na criação da nota.

---

### ✨ Phase 4 — Stylize

1. Crie 3 imagens de teste em `.tmp/test/` (use placeholders ou peça ao usuário).
2. Rode `/fetch_cards` nelas e mostre:
   - O markdown final de 1 card
   - O JSON enviado ao AnkiConnect
   - Screenshot conceitual do card no Anki
3. Espere feedback do usuário antes de Phase 5.

---

### 🛰️ Phase 5 — Trigger

1. Documente em `gemini.md` como instalar e ativar:
   - CustomJS apontando para `tools/`
   - Templater com user scripts habilitados
   - Comando customizado + atalho `Ctrl+Shift+F`
   - AnkiConnect webCorsOriginList com `app://obsidian.md`
2. Adicione **Maintenance Log** em `gemini.md`:
   - Como atualizar taxonomia de temas
   - Como fazer backup do `.tmp/processed.json`
   - Procedimento de re-export de cards `review_needed` após correção manual

---

## 🛑 Invariantes Críticas (não viole)

1. **Não use** Obsidian OCR Plugin nem Text Extractor — Gemini Vision faz extração e categorização em **uma chamada**.
2. **Não use** Terminal Plugin para lógica que precisa de `app.vault` — use **CustomJS**.
3. **Não use Python** no runtime do Obsidian — toda Layer 3 é **JavaScript**.
4. **Nunca mova** imagens do `_inbox/` para `_archive/` — sempre **copie** (move quebra `![[link]]` do card).
5. **Sempre normalize** nomes de deck (sem acento, `_` no lugar de espaço) antes de mandar ao AnkiConnect.
6. **Sempre faça dedup** por SHA-256 antes de processar uma imagem.
7. **Nunca exporte** ao Anki se `extraction_confidence < 0.70` OU `correct_answer == null`.
8. **Sempre throttle** chamadas Gemini (1s entre requisições mínimo).
9. **`gemini.md` é a única constituição** — não criar `claude.md` em paralelo.
10. **Halt + ask** ao final de cada Phase antes de avançar para a próxima.

---

## ✅ Definition of Done

O projeto está **completo** quando:

- [ ] `health_check.js` retorna todos os checks `ok: true`
- [ ] 3 imagens de teste reais foram processadas com sucesso (1 com gabarito, 1 sem, 1 com imagem clínica tipo ECG)
- [ ] Os 3 cards aparecem nos decks corretos no Anki Desktop
- [ ] Rodar `/fetch_cards` 2x **não duplica** cards (idempotência validada)
- [ ] `progress.md` documenta cada fase com timestamp
- [ ] `gemini.md` contém schema final + maintenance log
- [ ] Erro forçado (Anki fechado) é tratado com mensagem clara, sem crash

---

## 🎯 Primeira ação esperada

Ao receber este prompt, sua primeira mensagem deve ser:

> "Iniciando Protocol 0. Vou responder as 5 Discovery Questions com base na arquitetura recebida, depois criar a estrutura de pastas e os 4 arquivos de memória. Devo prosseguir?"

Aguarde o `OK` do usuário antes de qualquer escrita em disco.
