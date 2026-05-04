---
tipo: anotacao_aula
data_aula: 2026-02-12
professor:
  - Airton Zogaib
tema_relacionado: "[[GAS2_Apendicite Aguda]]"
tags:
  - unimes
  - aula_teorica
status_unimes_refino: true
disciplina:
  - Cirurgia Geral
dúvida: false
---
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
# Aula: Apresentação de Caso Clínico -> Apendicite Aguda
> [!question] Dúvidas Levantadas
> - [ ] Quando se opta pela incisão de Rokcey-Davis (Transversa), quando se opta pela de McBurney (Oblíqua), quando se opta pela incisão mediana? -> *Resposta:* Estética
> - [ ] 

> [!abstract] Resumo Clínico (Highlights)
> Pontos-chave da aula para revisão rápida.
> ```dataview
List FROM "015_Zettelkasten/22_Atomic_Notes"
WHERE contains(file.outlinks, this.file.link)
>```


 ```dataviewjs
// 1. Identifica o caminho exato da nota atual para evitar conflitos de nomes iguais
const currentPath = dv.current().file.path;

// 2. Busca na pasta de Atomic Notes e filtra quem faz referência à nota atual
const relNotes = dv.pages('"015_Zettelkasten/22_Atomic_Notes"')
    .where(p => p.file.outlinks.some(l => l.path === currentPath));

// 3. Mapeia os dados para construir as colunas
const rows = relNotes.map(p => [
    p.file.link,      // A nota que linkou para a sua
    p.file.inlinks,   // Notas que alimentam ela (Inlinks)
    p.file.outlinks   // Notas que ela alimenta (Outlinks)
]);

// 4. Renderiza a tabela caso existam resultados
if (rows.length > 0) {
    dv.table(["🧠 Nota Atômica", "⬅️ Inlinks (Vêm de)", "➡️ Outlinks (Vão para)"], rows);
} else {
    dv.paragraph("⚠️ *Nenhuma nota atômica linkada encontrada para este contexto.*");
}

```
## 1. Conceitos Fundamentais
*(Transcrição refinada do tablet)*

## 2. Fisiopatologia e Quadro Clínico

## 3. Diagnóstico e Exames

## 4. Conduta Terapêutica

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