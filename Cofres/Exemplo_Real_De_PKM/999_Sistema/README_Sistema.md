# 📘 Manual de Operações: Sistema MKB + LightNinja

> [!abstract] Filosofia do Sistema
> Este cofre não é um arquivo morto. É uma **Máquina de Aprovação**.
> Ele opera sob a arquitetura **Hub-Satélite**:
> * **Hubs (Temas):** Gerenciam o *status* do estudo (LightNinja). Não contêm matéria bruta.
> * **Satélites (Notas):** Contêm o conteúdo (Aulas, Fármacos, Erros).
> * **Cockpit (Dashboard):** Mostra apenas o que precisa de ação imediata.

---

## 🛠️ Stack Tecnológica (Plugins Obrigatórios)

Para o sistema funcionar, estes plugins devem estar instalados e configurados:

1.  **Dataview:**
    * *Configuração:* Ativar "Enable JavaScript Queries" e "Enable Inline JavaScript Queries".
2.  **Templater:**
    * *Configuração:* Apontar para `999_Sistema/Templates`. Ativar "Trigger on new file".
3.  **MetaBind:**
    * *Uso:* Permite clicar nos botões e checkboxes dentro das notas de Hub.
4.  **Multi-Column Markdown:**
    * *Uso:* Divide a tela do Dashboard em colunas (Navegação e Performance).
5.  **Export to Anki:**
    * *Uso:* Escaneia o cofre buscando flashcards para sincronizar.

---

## 🚀 Fluxo de Trabalho (Workflow)

### 1. Iniciando um Novo Tema (ex: "Asma")
1.  Vá para `010_MKB/011_BigAreas/Clínica_Médica` (ou a área correta).
2.  Crie uma nota com o nome da doença/tema.
3.  Aplique o template: **`TP_00_Hub_Tema`**.
4.  *Resultado:* O Hub nasce com todas as pendências zeradas (`false`).

### 2. Processando uma Aula (Unimes ou MedCurso)
1.  Vá para `020_Universidade/021_Aulas_Refinadas`.
2.  Crie a nota (ex: `Aula_Asma_Resumo`).
3.  Aplique o template: **`TP_01_Aula_Refinada`**.
4.  **CRUCIAL:** No campo `tema_relacionado`, digite `[[Asma]]`.
    * *Isso conecta a aula ao painel de controle do Hub.*

### 3. Criando Flashcards (Fora de USO)
Dentro de qualquer nota (Aula ou Erro), use a sintaxe:
```text
START
Basic
Frente do Card
Back: Verso do Card
Tags: asma lightninja
END
```


## 📂 Dicionário de Templates

|**Arquivo Template**|**Função**|**Onde Salvar a Nota**|
|---|---|---|
|**TP_00_Hub_Tema**|Painel de Controle. Gerencia o status.|`010_MKB/011_BigAreas/...`|
|**TP_01_Aula_Refinada**|Conteúdo teórico processado do tablet.|`020_Universidade/021_Aulas_Refinadas`|
|**TP_02_Erro_Residencia**|Análise de erro de questão + LightCards.|`030_Residência/031_Banco_Erros`|
|**TP_03_Farmaco**|Bula resumida (Mec. Ação, Posologia).|`010_MKB/012_Farmacopedia`|
|**TP_04_Procedimento**|Passo a passo técnico.|`010_MKB/014_Procedimentos`|
|**TP_05_Caso_Clinico**|Experiências de enfermaria/estágio.|`010_MKB/015_Casos_Clínicos`|

## 🆘 Solução de Problemas (Troubleshooting)

**1. O Gráfico do Dashboard sumiu ou deu erro.**

- _Causa provável:_ Você ainda não tem nenhum Hub com `qtd_total_questoes` maior que 0.
    
- _Solução:_ Preencha os dados de acerto/total em pelo menos um tema.
    

**2. As colunas do Dashboard quebraram (ficaram uma embaixo da outra).**

- _Causa provável:_ Erro na sintaxe do plugin Multi-Column.
    
- _Solução:_ Verifique se o bloco começa com `--- start-multi-column: ID` e termina com `--- end-multi-column ---`.
    

**3. Os botões de check no Hub não funcionam.**

- _Causa provável:_ Plugin MetaBind desativado.
    
- _Solução:_ Ative o plugin MetaBind.
    

**4. Mudei o status para "Feito" mas o Dashboard não atualizou.**

- _Solução:_ O Dataview às vezes leva alguns segundos. Tente fechar e abrir o Dashboard ou forçar uma atualização.
    

---

> [!quote] Mantra _O sistema serve para reduzir o atrito. Se gastar mais tempo organizando do que estudando, simplifique._