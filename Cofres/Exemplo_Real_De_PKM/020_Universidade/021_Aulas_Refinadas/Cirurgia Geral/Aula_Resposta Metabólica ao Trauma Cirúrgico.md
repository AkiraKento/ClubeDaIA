---
tipo: anotacao_aula
data_aula: 2026-02-12
professor:
  - João Paulo
tema_relacionado: "[[CIR1_Resposta Metabólica ao Trauma|Resposta Metabólica ao Trauma]]"
tags:
  - unimes
  - aula_teorica
status_unimes_refino: true
disciplina:
  - Cirurgia Geral
dúvida: true
---

# 📝 Aula: Resposta Endócrina Metabólica Imune ao Trauma Cirúrgico 

> [!question] Dúvidas Levantadas
> - [ ] Para diminuir a REMIT endócrina qual a diferença entre anestésico peridural e anestesia profunda? -> *Resposta:*
> - [ ] 

> [!abstract] Resumo Clínico (Highlights)
> Pontos-chave da aula para revisão rápida.
> ```dataview
List  FROM "015_Zettelkasten/22_Atomic_Notes"
WHERE contains(file.outlinks, this.file.link) SORT file.link ASC
>
>
>
>```


```dataviewjs
// 1. Configurações da Árvore
const maxDepth = 2; // Profundidade: 0 (Direto), 1 (Outlinks da Nota), 2 (Outlinks dos Outlinks)
const current = dv.current();

// 2. Função de Construção da Árvore
function buildTree(links, depth, visitedPaths) {
    if (depth > maxDepth || !links || links.length === 0) return "";
    
    let tree = "";
    let indent = "    ".repeat(depth); // 4 espaços para criar a sublista no Markdown
    
    for (let link of links) {
        let path = link.path;
        
        // Proteção contra Loops: Se a nota já está neste caminho específico, pula.
        if (visitedPaths.has(path)) continue;
        
        // Cria uma "memória" isolada para este galho não interferir nos outros
        let branchVisited = new Set(visitedPaths);
        branchVisited.add(path);
        
        // Marcador visual (opcional para elegância)
        let prefix = depth === 0 ? "- " : "- ↪️ ";
        tree += `${indent}${prefix}${link}\n`;
        
        // Entra na nota e busca os links que apontam para FORA dela (Outlinks)
        let page = dv.page(path);
        if (page && page.file.outlinks && page.file.outlinks.length > 0) {
            tree += buildTree(page.file.outlinks, depth + 1, branchVisited);
        }
    }
    return tree;
}

// 3. Inicialização e Renderização
// Inicia a memória marcando a nota atual para ela não aparecer como "filha" de si mesma
let initialVisited = new Set([current.file.path]);

let inTree = buildTree(current.file.inlinks, 0, initialVisited);
let outTree = buildTree(current.file.outlinks, 0, initialVisited);

dv.header(3, "📥 Raízes (O que gerou esta nota)");
dv.paragraph(inTree ? inTree : "- Nenhuma nota aponta para cá.");

dv.header(3, "📤 Ramos (Para onde esta nota leva)");
dv.paragraph(outTree ? outTree : "- Esta nota não aponta para outras.");
```
## 1. Conceitos Fundamentais
*(Transcrição refinada do tablet)*

## 2. Fisiopatologia e Quadro Clínico

## 3. Diagnóstico e Exames

## 4. Conduta Terapêutica
### 💊 Farmacologia Relacionada
```dataview
LIST classe_farmacologica FROM "010_MKB/012_Farmacopedia"
WHERE contains(file.outlinks, this.file.link)
```
