---
tipo: anotacao_aula
data_aula: 2026-02-26
professor:
tema_relacionado: "[[GAS3_Colecistite Aguda]]"
tags:
  - unimes
  - aula_teorica
status_unimes_refino: false
disciplina:
  - Cirurgia Geral
dúvida: false
---

![[Recording 20260226110257.m4a]]

![[Recording 20260226093344.m4a]]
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
label: Local Graph
icon: ""
style: default
class: ""
cssStyle: ""
backgroundImage: ""
tooltip: Open Local Graph
id: localgraphbutton
hidden: false
actions:
  - type: command
    command: graph:open-local

```
# 📝 Aula: Sem título
> [!question] Dúvidas Levantadas
> - [ ] (Inserir dúvida) -> *Resposta:*
> - [ ] 

[[GAS3_Colangite Aguda]]
```dataviewjs
// 1. Configurações da Árvore
const maxDepth = 8; // Profundidade máxima de exploração
const current = dv.current();

// 2. Função de Construção do Mapa Mental (HTML Limpo)
function buildMindMap(links, depth, visitedPaths) {
    if (depth > maxDepth || !links || links.length === 0) return "";
    
    // Fio condutor vertical do mapa mental
    let html = "<ul style='list-style-type: none; padding-left: 1.5em; margin: 4px 0; border-left: 1px solid var(--background-modifier-border);'>";
    let hasItems = false;
    
    for (let link of links) {
        let path = link.path;
        
        // Anti-loop: impede que a árvore rode infinitamente
        if (visitedPaths.has(path)) continue;
        hasItems = true;
        
        let branchVisited = new Set(visitedPaths);
        branchVisited.add(path);
        
        let page = dv.page(path);
        if (!page) continue; // Segurança extra
        
        // O SEGREDO: Pega apenas o nome limpo da nota, ignorando a pasta
        let cleanName = page.file.name;
        // Transforma no link nativo do Obsidian
        let clickableLink = `<a class="internal-link" data-href="${path}" href="${path}" style="text-decoration: none;">${cleanName}</a>`;
        
        let childrenHtml = "";
        
        // Busca filhos (Outlinks)
        if (depth < maxDepth && page.file.outlinks && page.file.outlinks.length > 0) {
            childrenHtml = buildMindMap(page.file.outlinks, depth + 1, branchVisited);
        }
        
        html += "<li style='margin: 6px 0;'>";
        
        if (childrenHtml !== "") {
            // Nó Expansível (Tem filhos)
            html += `<details><summary style="cursor: pointer; font-weight: 500; outline: none; color: var(--text-normal);">📂 ${clickableLink}</summary>`;
            html += childrenHtml;
            html += "</details>";
        } else {
            // Nó Final / Folha Atômica (Não aponta para mais nada)
            html += `<div style="margin-left: 18px; color: var(--text-muted); display: flex; align-items: center; gap: 5px;">📄 ${clickableLink}</div>`;
        }
        
        html += "</li>";
    }
    
    html += "</ul>";
    return hasItems ? html : "";
}

// 3. Inicialização e Renderização
let initialVisited = new Set([current.file.path]);

let inTree = buildMindMap(current.file.inlinks, 0, initialVisited);
let outTree = buildMindMap(current.file.outlinks, 0, initialVisited);

dv.header(3, "📥 Raízes (O que gerou esta nota)");
if (inTree) {
    dv.paragraph(inTree);
} else {
    dv.paragraph("<span style='color: var(--text-muted);'>- Nenhuma nota aponta para cá.</span>");
}

dv.header(3, "📤 Ramos (Para onde esta nota leva)");
if (outTree) {
    dv.paragraph(outTree);
} else {
    dv.paragraph("<span style='color: var(--text-muted);'>- Esta nota não aponta para outras.</span>");
}
```



## 1. Fisiopatologia e Quadro Clínico

## 2. Diagnóstico e Exames

## 3. Conduta Terapêutica

### 💊 Farmacologia Relacionada
```dataview
LIST classe_farmacologica FROM "010_MKB/012_Farmacopedia"
WHERE contains(file.outlinks, this.file.link)
```


---
