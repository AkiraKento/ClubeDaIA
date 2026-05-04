---
tipo: hub_tema
area: <% tp.file.folder() %>
data_criacao: <% tp.date.now("YYYY-MM-DD") %>
tags:
  - medicina
  - hub
status_oslercards: false
status_medcards: false
status_aula_medcurso: false
status_ninjacards: false
status_questoes: false
qtd_total_questoes: 0
qtd_acertos: 0
status_lightcards: false
status_unimes_aula: false
status_unimes_refino: false
status_shadowcards: false
aliases:
---

# 🎛️ Hub: <% tp.file.title %>

## 1. 🥷 Controle LightNinja

| Etapa                      |             Status             |                Check                 |
| :------------------------- | :----------------------------: | :----------------------------------: |
| **1. MedCards**            |   `VIEW[{status_medcards}]`    |   `INPUT[toggle:status_medcards]`    |
| **1.OslerCards**           |  `VIEW[{status_oslercards}]`   |  `INPUT[toggle:status_oslercards]`   |
| **2. Aula MedCurso**       | `VIEW[{status_aula_medcurso}]` | `INPUT[toggle:status_aula_medcurso]` |
| **3. NinjaCards**          |  `VIEW[{status_ninjacards}]`   |  `INPUT[toggle:status_ninjacards]`   |
| **4. Questões Residência** |   `VIEW[{status_questoes}]`    |   `INPUT[toggle:status_questoes]`    |
| **5. LightCards**          |  `VIEW[{status_lightcards}]`   |  `INPUT[toggle:status_lightcards]`   |

> [!chart] Performance Atual
> **Acertos:** `INPUT[number:qtd_acertos]` / **Total:** `INPUT[number:qtd_total_questoes]`
>
> *Aproveitamento:* `$= const p = dv.current(); p.qtd_total_questoes > 0 ? "**" + Math.round((p.qtd_acertos / p.qtd_total_questoes) * 100) + "%**" : "Sem dados"`

---

## 2. 🎓 Controle Unimes

| Etapa | Status | Check |
| :--- | :---: | :---: |
| **1. Aula Presencial** | `VIEW[{status_unimes_aula}]` | `INPUT[toggle:status_unimes_aula]` |
| **2. Refino (Tablet -> Obsidian)** | `VIEW[{status_unimes_refino}]` | `INPUT[toggle:status_unimes_refino]` |
| **3. ShadowCards** | `VIEW[{status_shadowcards}]` | `INPUT[toggle:status_shadowcards]` |

---

## 3. 🛰️ Satélites de Conhecimento

### 📝 Aulas Refinadas (Conteúdo)

```dataview
LIST FROM "020_Universidade/021_Aulas_Refinadas"
WHERE contains(file.outlinks, this.file.link) OR contains(file.name, this.file.name)
```

### 🚫 Banco de Erros (Residência)
```dataview
LIST motivo_erro FROM "030_Residência/031_Banco_Erros"
WHERE contains(file.outlinks, this.file.link) OR contains(file.name, this.file.name)
```

### 💊 Farmacologia Relacionada
```dataview
LIST classe_farmacologica FROM "010_MKB/012_Farmacopedia"
WHERE contains(file.outlinks, this.file.link)
```