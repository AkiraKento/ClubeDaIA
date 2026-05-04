---
tipo: moc
area: <% tp.file.folder() %>
data_criacao: <% tp.date.now("YYYY-MM-DD") %>
tags: [medicina, moc, mapa_mental]
---

# 🗺️ MOC: <% tp.file.title %>

--- start-multi-column: MOC_Stats_<% tp.file.creation_date("Hmmss") %>
```column-settings
Number of Columns: 2
Border: off
Shadow: off
Column Spacing: 10px
```

> [!alert] Atenção Imediata (Assistir MedAula) _Temas nesta pasta que precisam de ação._
>```dataview
>TABLE WITHOUT ID file.link as "Tema", "🔴 Aula" as "Falta" FROM "" WHERE file.folder = this.file.folder AND status_medcards = true AND status_aula_medcurso = false LIMIT 3
>```

--- column-break ---

> [!alert] Atenção Imediata (Criar NinjaCards) _Temas nesta pasta que precisam de ação._
>```dataview
>TABLE WITHOUT ID file.link as "Tema", "🟡 Flashcards" as "Falta"
>FROM ""
>WHERE file.folder = this.file.folder AND status_aula_medcurso = true AND status_ninjacards = false
>LIMIT 3
>```

--- end-multi-column ---

```dataviewjs
 // 1. Configuração e Coleta
const currentFolder = dv.current().file.folder;
// CORREÇÃO AQUI: Adicionado o sinal ">" que faltava
const pages = dv.pages('"' + currentFolder + '"').where(p => p.qtd_total_questoes > 0);

let acertos = 0;
let total = 0;

pages.forEach(p => {
    acertos += (p.qtd_acertos || 0);
    total += (p.qtd_total_questoes || 0);
});

const perc = total > 0 ? Math.round((acertos / total) * 100) : 0;

// 2. Definição de Cores
const cLow = "#ff6384";
const cMed = "#ffcd56";
const cHigh = "#4bc0c0";
const color = perc < 50 ? cLow : (perc < 80 ? cMed : cHigh);

// 3. Construção do HTML (Concatenado linha a linha para segurança)
const htmlText = '<div style="font-family:var(--font-ui);">' +
    '<div style="display:flex; justify-content:space-between; font-size:13px; margin-bottom:4px; color:var(--text-normal);">' +
        '<span style="font-weight:600;">Domínio do Tema</span>' +
        '<span>' + perc + '% <span style="opacity:0.6;">(' + total + 'q)</span></span>' +
    '</div>' +
    '<div style="width:100%; background-color:var(--background-modifier-border); height:8px; border-radius:4px; overflow:hidden;">' +
        '<div style="width:' + perc + '%; background-color:' + color + '; height:100%; border-radius:4px;"></div>' +
    '</div>' +
'</div>';

dv.paragraph(htmlText);

```


## 🧠 Atlas do Conhecimento (Curadoria)

> [!tip] Como usar este mapa Utilize Callouts para agrupar as doenças por **lógica clínica**, não alfabética. Apague este aviso e comece a estruturar.

### 1. Grandes Síndromes / Anatomia

> [!example]- Exemplo: Doenças do Esôfago
> 
> - **Distúrbios Motores:** 
>     
> - **Doença do Refluxo:** 
>     
>     - _Complicações:_ 
>         

### 2. Patologias Específicas

> [!example]- Grupo 2
> 
> - [[Link para Doença]]
>
>

## 🔍 Rede de Segurança (Automático)

### 👻 Notas Órfãs (Inbox)

_Hubs criados nesta pasta que **ainda não foram linkados** no Atlas acima. Organize-os!_
```dataview
TABLE status_questoes as "Questões Feitas?" FROM "" WHERE file.folder = this.file.folder AND !contains(this.file.outlinks, file.link) AND file.name != this.file.name AND tipo = "hub_tema" SORT file.mtime desc
```
🗃️ Índice Completo (Backstage)
```dataview
TABLE WITHOUT ID file.link as "Tema", qtd_total_questoes as "Questões", qtd_acertos as "Acertos" FROM "" WHERE file.folder = this.file.folder AND tipo = "hub_tema" SORT file.name asc
```