---
date: 2026-05-04
type: presentation_note
project: Apresentação Clube da IA
ai-first: true
---
## For future Claude
Descreve a dinâmica de orquestração agêntica: o papel fundamental do CLAUDE.md como diretriz inegociável, comandos Slash interativos e o processo de Human-in-the-loop.

# 3. Fluxos Práticos e Comandos

Para que a inteligência não recaia em "adivinhação", a estrutura do PKM é guiada de forma ditatorial por uma constituição cibernética, associada a macros de comando pré-programadas e controle humano.

## A Constituição do Cofre: `_CLAUDE.md`
Localizado na raiz do cofre, este é o primeiro arquivo lido pelo agente. Ele estabelece:
- **Papéis Profissionais:** A IA sabe que atende a um "Cirurgião Médico Especializado", adaptando a densidade dos termos.
- **Geografia de Armazenamento:** Proíbe a criação de pastas caóticas e dita regras estritas de nomenclatura e inserção de dados.
- **Despejo de Sessão (Logs):** Ao fechar o terminal, a IA resume onde parou e salva em `/Dev Logs/`. Na próxima abertura, ela recupera imediatamente essa memória sem precisar reler o cofre.

## O "Human-in-the-Loop"

A execução técnica ocorre localmente e em alta velocidade, mas respeitando fases de validação:
1. **Intenção (Humano):** Pede-se, por exemplo: "Refatore os dados de pacientes em um JSON Canvas".
2. **Processamento (Agente):** Claude levanta a lógica.
3. **Loop Humano (Aprovação):** Antes de sobrescrever ou deletar milhares de arquivos, o agente pausa e solicita autorização (Y/N).
4. **Execução:** Aplicação definitiva e segura localmente.

## Principais Slash Commands de Orquestração

Macros (`/`) automatizam pipelines de assimilação massiva:
- `/process-inbox`: O agente consome rascunhos amorfos da Caixa de Entrada, gera metadados padronizados estruturados e redistribui para as pastas perenes sem fricção manual.
- `/research`: Busca ativamente por literatura (via ferramentas conectadas), destila os *papers* encontrados e os arquiva criando wikilinks para patologias correlatas já existentes.
- `/emerge` (ou `/trace`): O agente passeia randômicamente pelo grafo de arquivos, conectando fatos que o humano não notou (Ex: correlações entre protocolos médicos esquecidos há 2 anos).
- `/log`: Grava autonomamente relatórios cronológicos de tudo o que foi modificado pelo agente, garantindo rastreabilidade diária.

⬅️ Anterior: [[02_Arquitetura_Claude_e_Obsidian]] | Hub: [[00_Apresentação_Clube_da_IA_Hub]] | Próximo: [[04_Aplicações_Medicas_Endolife]] ➡️
