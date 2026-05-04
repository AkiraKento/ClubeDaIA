---
tipo: anotacao_aula
data_aula: 2026-02-19
professor:
  - Airton Zogaib
tema_relacionado: (Inserir Link do Hub Aqui)
tags:
  - unimes
  - aula_teorica
status_unimes_refino: false
disciplina:
  - Cirurgia Geral
dúvida: false
---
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

> [!abstract] Resumo Clínico (Highlights)
> Pontos-chave da aula para revisão rápida.
> ```dataview
List tags FROM "015_Zettelkasten/22_Atomic_Notes"
WHERE contains(file.outlinks, this.file.link)
>```

## 1. Fisiopatologia e Quadro Clínico

## 2. Diagnóstico e Exames

## 3. Conduta Terapêutica

### 💊 Farmacologia Relacionada
```dataview
LIST classe_farmacologica FROM "010_MKB/012_Farmacopedia"
WHERE contains(file.outlinks, this.file.link)
```


---
