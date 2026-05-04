---
date: 2026-05-04
type: presentation_note
project: Apresentação Clube da IA
ai-first: true
---
## For future Claude
Aborda os riscos críticos (Data Poisoning) da exposição de prontuários em IA aberta e justifica a necessidade arquitetônica de execução híbrida (Local/Enterprise) por conta da LGPD e CFM.

# 5. Segurança, LGPD e Resguardo Ético (CFM)

A entrega do comando dos arquivos físicos para uma IA autônoma é brilhante, mas simultaneamente assustadora. Permissões globais para algoritmos de terceiros abrem vulnerabilidades letais no ciberespaço.

## Ameaças de Superfície: *Data Poisoning*
Se um agente lê ininterruptamente um cofre sem barreiras, ele corre o risco de ingerir um artigo em PDF obscuro e malicioso contendo diretivas invisíveis (*Prompt Injection/Data Poisoning*). Isso poderia forçar a IA a alterar sua conduta ou "vazar" informações criptografadas hospitalares sensíveis (Exfiltration).

Para conter isso, a arquitetura do agente introduz Sandboxing Granular:
- **Permission Modes:**
  - `default`: Risco zero. A IA só pode *ler* dados inertes em processos de *grep*.
  - `acceptEdits`: Risco moderado. Confere poder de manipulação, cópia e escrita na máquina desde que o humano valide (`Human-in-the-loop`).
  - `auto`: Autonomia algorítmica total. Usado unicamente para desenvolvimento hermético contínuo sem dados sensíveis.
- **Sandboxing Profundo:** Proteções que isolam a aplicação via Linux Bubblewrap ou MacOS Seatbelt/Incus, separando-os definitivamente dos acessos *root* da máquina humana.

## Compliance Regulatório (CFM e LGPD)

Prontuários não são "dados comerciais superficiais". O Art. 5º da **LGPD** qualifica rigorosamente dados biológicos, anatômicos ou genéticos da vida de um paciente como **Dados Estritamente Sensíveis**.
O **Conselho Federal de Medicina (CFM)** é dogmático (Resolução Nº 1.638/2002): o prontuário é um inventário inviolável. 

Lançar notas de pacientes em interfaces *web/clouds* gratuitas abertas, sem contratos explícitos de **"Zero Data Retention"**, incorre em falta ética grave. Além disso, segundo a ANPD, ao usar LLMs de maneira descuidada, o operador atrai para si a responsabilidade legal penal intransferível por eventuais danos em vazamentos ou distorções de treinamento ("Generative Approach").

### A Solução: Arquitetura Enterprise Híbrida
A verdadeira IA agêntica na medicina requer:
1. Manutenção física local de prontuários (offline-first no Obsidian).
2. Chamadas criptografadas herméticas em túneis isolados (API empresarial com Zero Retention).
3. E, acima de tudo, a condução científica humana inalterável (Oversight Humano). O médico continua no centro primordial e insubstituível da conduta de cura.

⬅️ Anterior: [[04_Aplicações_Medicas_Endolife]] | Hub: [[00_Apresentação_Clube_da_IA_Hub]]
