---
cssclass: dashboard
---
# Bases Buttons
```meta-bind-button
label: Open "Aulas"
icon: ""
style: default
class: ""
cssStyle: ""
backgroundImage: ""
tooltip: Opens Unimes Bases
id: openaulas
hidden: false
actions:
  - type: open
    link: obsidian://open?vault=Akira's%20MKB&file=001_Cockpit%2FControl_Hub.base
    newTab: true
```
```meta-bind-button
label: Open "Hubs"
icon: ""
style: default
class: ""
cssStyle: ""
backgroundImage: ""
tooltip: Opens Hubs_Temáticos Bases
id: openaulas
hidden: false
actions:
  - type: open
    link: obsidian://open?vault=Akira's%20MKB&file=001_Cockpit%2FControl_Hub.base
    newTab: true
```
# 🩺 Medical Cockpit

--- start-multi-column: Cockpit_Nav_Section
```column-settings
Number of Columns: 2
Border: off
Shadow: off
Column Spacing: 10px
````

> [!ATLAS] Big Areas
> 
> - [[00_MOC_Clinica_Medica|⚕️ Clínica Médica]]
>     
> - [[00_MOC_Cirurgia|🔪 Cirurgia Geral]]
>     
> - [[00_MOC_Pediatria|🧸 Pediatria]]
>     
> - [[00_MOC_GO|🌸 Ginecologia & Obstetrícia]]
>     
> - [[MOC_Preventiva|🛡️ Preventiva]]
>     

--- column-break ---

> [!PILL] Ferramentas
> 
> - [[MOC_Farmacopedia.base|💊 Farmacopedia]]
>     
> - [[MOC_Protocolos|📋 Protocolos & Scores]]
>     
> - [[MOC_Procedimentos|💉 Procedimentos]]
>     
> - [[MOC_Casos|📂 Casos Clínicos]]
>     

--- end-multi-column ---

## Corra atrás! Aula da Faculdade sem PréCards realizados.
```dataview
TABLE WITHOUT ID file.link as "Tema", area as "Big Area"
FROM "010_MKB/011_BigAreas"
WHERE status_medcards = false AND status_oslercards = false AND status_unimes_aula = true
SORT file.name ASC
```

## 🥷 Radar LightNinja: Próximos Passos

### 0. Jumpstart: Fazer PréCards
```dataview
TABLE WITHOUT ID file.link as "Tema", area as "Big Area"
FROM "010_MKB/011_BigAreas"
WHERE status_medcards = false AND status_oslercards = false
SORT file.name ASC
```

### 🔴 1. Prioridade: Assistir Aula MedCurso
*Temas com MedCards feitos, mas Aula Teórica pendente.*
```dataview
TABLE WITHOUT ID file.link as "Tema", area as "Big Area"
FROM "010_MKB/011_BigAreas"
WHERE status_medcards = true or status_oslercards = true AND status_aula_medcurso = false
SORT file.name ASC
```


### 🟡 2. Prioridade: Confecção de NinjaCards
_Aula assistida. Hora de consolidar com flashcards._
```dataview
TABLE WITHOUT ID file.link as "Tema", area as "Big Area"
FROM "010_MKB/011_BigAreas"
WHERE status_aula_medcurso = true AND status_ninjacards = false
```


### 🟢 3. Prioridade: Questões de Residência
_Consolidado. Hora de testar._
```dataview
TABLE WITHOUT ID file.link as "Tema", area as "Big Area"
FROM "010_MKB/011_BigAreas"
WHERE status_ninjacards = true AND status_questoes = false
```

### 4. Prioridade: Confecção de LightCards
_Extraindo o leite da pedra._
```dataview
TABLE WITHOUT ID file.link as "Tema", area as "Big Area"
FROM "010_MKB/011_BigAreas"
WHERE status_questoes = true AND status_lightcards = false
```


## 🎓 Ciclo Unimes (Anotações Tablet)

### 📝 Pendência: Refinamento (Tablet -> Obsidian)
_Aulas anotadas no tablet que precisam ser transcritas/refinadas para o MKB._
```dataview
LIST FROM "020_Universidade/021_Aulas_Refinadas" 
WHERE status_unimes_refino = false
```
### 🃏 Pendência: ShadowCards
_Notas refinadas prontas, falta gerar flashcards._
```dataview
TABLE WITHOUT ID file.link as "Tema" 
FROM "010_MKB/011_BigAreas" 
WHERE status_unimes_refino = true AND status_shadowcards = false
```

## 📊 Performance Global

--- start-multi-column: Cockpit_Performance
```column-settings
Number of Columns: 2
Border: off
Shadow: off
Column Spacing: 10px
````


> > [!fail] Banco de Erros Recentes 
> > 
> > ```dataview 
> > TABLE WITHOUT ID file.link as "Questão/Tema", motivo_erro as "Motivo" FROM "030_Residência/031_Banco_Erros" SORT file.cday DESC LIMIT 5
> > ```

--- column-break ---

> > [!chart] Top Performances (Aproveitamento) _Temas com mais de 10 questões feitas, ordenados por % de acerto._ 
> > 
> > ```dataview
> >  TABLE WITHOUT ID file.link as "Tema", (qtd_acertos / qtd_total_questoes) * 100 as "Aproveitamento %", qtd_total_questoes as "Qtd" FROM "010_MKB/011_BigAreas" WHERE qtd_total_questoes >= 10 SORT (qtd_acertos / qtd_total_questoes) DESC LIMIT 5
> >  ```

--- end-multi-column ---

 ```dataviewjs
 // 1. Configuração e Coleta
const pages = dv.pages('"010_MKB/011_BigAreas"').where(p => p.qtd_total_questoes > 0);
const cLow = "#ff6384";
const cMed = "#ffcd56";
const cHigh = "#4bc0c0";

if (pages.length === 0) {
    dv.paragraph("⚠️ **Ainda não há dados.**<br>Preencha 'Acertos' e 'Total' nos Hubs.");
} else {
    let html = "";
    let globalAcertos = 0;
    let globalTotal = 0;
    let areas = {};

    pages.forEach(p => {
        let acertos = p.qtd_acertos || 0;
        let total = p.qtd_total_questoes || 0;
        globalAcertos += acertos;
        globalTotal += total;
        let parts = p.file.folder.split("/");
        let areaName = parts.length > 2 ? parts[2] : "Geral";
        if (!areas[areaName]) areas[areaName] = {a: 0, t: 0};
        areas[areaName].a += acertos;
        areas[areaName].t += total;
    });

    function drawBar(label, acertos, total) {
        let perc = total > 0 ? Math.round((acertos / total) * 100) : 0;
        let color = perc < 50 ? cLow : (perc < 80 ? cMed : cHigh);
        return `<div style="margin-bottom:12px; font-family:var(--font-ui);"><div style="display:flex; justify-content:space-between; font-size:13px; margin-bottom:4px; color:var(--text-normal);"><span style="font-weight:600;">${label}</span><span>${perc}% <span style="opacity:0.6; font-size:11px;">(${total}q)</span></span></div><div style="width:100%; background-color:var(--background-modifier-border); height:8px; border-radius:4px; overflow:hidden;"><div style="width:${perc}%; background-color:${color}; height:100%; border-radius:4px;"></div></div></div>`;
    }

    html += drawBar("🌍 Performance Global", globalAcertos, globalTotal);
    html += "<hr style='margin:15px 0; border:none; border-top:1px solid var(--background-modifier-border);'>";

    for (let [name, data] of Object.entries(areas)) {
        let cleanName = name.replace(/_/g, " ");
        html += drawBar(cleanName, data.a, data.t);
    }

    dv.paragraph(html);
}
```