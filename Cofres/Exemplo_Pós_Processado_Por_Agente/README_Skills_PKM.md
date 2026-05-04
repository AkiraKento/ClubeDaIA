# Guia de Usabilidade das Skills IA no seu PKM

Este documento explica como as ferramentas (skills) de inteligência artificial agêntica transformam o seu Personal Knowledge Management (PKM) de um repositório estático em um ecossistema vivo e autônomo. 

No processamento deste cofre, simulamos a atuação de 4 skills fundamentais do pacote `obsidian-second-brain`. Abaixo detalhamos a função e a usabilidade prática de cada uma no seu fluxo de trabalho:

## 1. `obsidian-init` (Mapeamento e Fundação)
**O que faz:** Varre o cofre por completo e estabelece a infraestrutura necessária para que o agente (Claude) consiga se localizar e operar com contexto total e imediato.
**Usabilidade Prática:**
- **`_CLAUDE.md`**: Cria o "manual de instruções" do seu cofre. A IA sempre lerá este arquivo antes de atuar. Nele constam regras de formatação obrigatórias (ex: *AI-First*, uso correto de tags, etc.), quem você é e quais os seus focos atuais.
- **`index.md`**: Um mapa inteligente (índice) agrupado por pastas. Ao invés da IA ter que pesquisar às cegas a cada requisição, ela visualiza todas as suas notas por ali para achar a correta, poupando tempo e tokens.
- **`log.md`**: Um registro das intervenções primárias para auditoria do sistema.

## 2. `obsidian-log` (Registro Autônomo de Sessões)
**O que faz:** Documenta de forma estruturada as mudanças, decisões e avanços alcançados em uma sessão de estudo, desenvolvimento ou pesquisa.
**Usabilidade Prática:**
- Livra você do trabalho manual de registrar "o que eu fiz hoje".
- A skill infere automaticamente em qual projeto/assunto você estava trabalhando com base no seu bate-papo com o agente, salva um log formatado na pasta `Dev Logs/` e ainda cria links nas suas notas diárias (`Daily Notes`) ou notas de projeto para fácil recuperação futura.

## 3. `obsidian-find` (Busca Inteligente Orientada a Contexto)
**O que faz:** Realiza buscas no seu cofre, mas, ao invés de devolver apenas uma lista de títulos de arquivos, retorna **contextos qualificados**.
**Usabilidade Prática:**
- Essencial para interações rápidas. Quando você pede "Me lembre o que anotei sobre Anemia Ferropriva", a skill encontra o arquivo exato (`Aula_Introdução a Anemias...`), extrai os blocos de texto (excertos) em que o termo é citado e o tipo da nota.
- Permite que o próprio agente consulte rapidamente os seus protocolos médicos antes de gerar novos Flashcards, sem precisar ler o cofre inteiro.

## 4. `obsidian-emerge` (Descoberta de Padrões e Insights)
**O que faz:** Atua como um analista proativo do seu segundo cérebro. Lê de forma paralela seus diários, notas novas, projetos e ideias, buscando apontar conexões sutis.
**Usabilidade Prática:**
- Gera o arquivo `Pattern_Report.md`.
- Ele observa as entrelinhas. Por exemplo: se você tem anotado frequentemente desafios em juntar o conteúdo do "UpToDate" com a "Aula da Unimes", o `emerge` identifica isso como um *padrão de fricção*, apontando o problema formalmente.
- Aponta para onde sua curiosidade está indo naturalmente (ex: "Você criou 5 notas não relacionadas sobre Hematologia esta semana, que tal iniciar um projeto organizado para gerar decks de Anki sobre isso?").

---

**Resumo da Dinâmica**: As skills não são apenas comandos executados isoladamente. Elas funcionam em malha. O `obsidian-init` ensina a IA a ler seu cofre. O `obsidian-find` alimenta a IA com o conhecimento que você já possui lá dentro. O `obsidian-log` documenta as ações geradas por vocês dois, e o `obsidian-emerge` lê esses mesmos logs e notas para descobrir o que você precisa focar em seguida. É o ciclo fechado de um verdadeiro "Segundo Cérebro" autônomo.
