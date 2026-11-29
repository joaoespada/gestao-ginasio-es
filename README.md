# Sistema de Gestão de Ginásio

Projeto desenvolvido no âmbito da Unidade Curricular de **Engenharia de Software** (Licenciatura em Engenharia Informática — ISTEC Lisboa, 2026/2027).

O sistema visa automatizar a gestão operacional de um ginásio, focando-se no registo de membros, validação de acessos por plano de adesão e agendamento de aulas de grupo com controlo rigoroso de lotação e listas de espera automáticas.

---

## Equipa (Grupo 3)

* **André Oliveira - 45361**
* **Diogo Mata - 2024054**
* **João Espada - 2024499**

---

## Casos de Uso Principais (Âmbito do Sistema)

A implementação foca-se nos fluxos críticos de negócio do domínio:

1. **Registo de Membros e Planos:** Criação de ficha de cliente (com dados fictícios) e associação a tipologias de plano com regras específicas (ex.: *Livre Trânsito*).
2. **Controlo de Check-in e Lotação do Espaço:** Validação em tempo real do estado da subscrição e das restrições horárias do plano à entrada, atualizando a lotação atual do ginásio.
3. **Agendamento de Aulas de Grupo:** Reserva de vagas no mapa semanal com validação estrita da capacidade máxima da sala e prevenção de inscrições duplicadas.
4. **Gestão Automática de Listas de Espera:** Inscrição em lista de espera quando uma aula esgota e promoção automática do primeiro elemento em fila aquando de um cancelamento.

---

## Metodologia e Regras de Engenharia

* **Modelo de Processo:** Desenvolvimento **Iterativo e Incremental**, operacionalizado através de **Scrum** (2 Sprints de construção em janeiro) combinado com práticas técnicas de **eXtreme Programming (XP)**, nomeadamente *Test-Driven Development (TDD)* e revisão em par humano-IA.
* **Engenharia de Requisitos:** Especificação em linguagem estruturada inspirada nas boas práticas da norma **IEEE 830 / ISO/IEC/IEEE 29148** (identificador, título, descrição com *"O sistema deve..."*, fonte, prioridade MoSCoW e critérios de aceitação verificáveis e mensuráveis).
* **Fluxo de Trabalho Git e Controlo de Qualidade:**
  * **Histórico verdadeiro e atómico:** Cada elemento efetua os seus próprios *commits* com mensagens descritivas iniciadas por verbo no presente, sem reescrita de histórico.
  * **Branches e Pull Requests:** O trabalho paralelo (documentação de requisitos e código) é desenvolvido em ramos dedicados (ex.: `docs/...`, `feature/...`) e integrado na `main` mediante *Pull Request* revisto por outro membro do grupo.
  * **Inspeção pré-commit:** Utilização sistemática de `git diff` para auditar alterações (especialmente sugestões assistidas por IA) antes de cada *commit*.
  * **Rastreabilidade e Privacidade:** Ligação contínua entre necessidades, requisitos, casos de uso, componentes e testes; utilização exclusiva de dados fictícios e proteção de segredos via `.gitignore`.

---

## Documentação de Engenharia (`docs/`)

Todos os artefactos do projeto são mantidos em Markdown e diagramas textuais (Mermaid / PlantUML) versionados no repositório:

### E1 — Visão e Plano
* [Visão do Sistema e Âmbito](docs/visao_e_ambito.md) — Problema de negócio, perfis de utilizadores e exclusões (*out of scope*).
* [Análise de Stakeholders](docs/stakeholders.md) — Identificação, matriz poder-interesse, canais de comunicação e gestão de conflitos.
* [Registo de Riscos](docs/riscos.md) — Matriz probabilidade-impacto e planos de mitigação (incluindo riscos específicos do uso de IA).
* [Modelo de Processo](docs/processo.md) — Justificação da escolha do modelo Iterativo/Incremental (Scrum + XP) face ao Cascata Revisto.
* [Product Backlog](docs/backlog.md) — *Product Goal*, histórias de utilizador (INVEST) priorizadas por MoSCoW e critérios de aceitação.
* [Definition of Done (DoD)](docs/dod.md) — Critérios transversais de qualidade e verificação para conclusão de incrementos.

### E2 — Requisitos *(prazo: 6 de dezembro)*
* [Especificação de Requisitos](docs/requisitos.md) — Requisitos funcionais (RF) e não funcionais (RNF) numerados, em linguagem estruturada e com critérios de aceitação verificáveis.
* [Casos de Uso](docs/casos_de_uso.md) — Diagrama de casos de uso em texto e especificação detalhada dos fluxos principais e alternativos.
* [Matriz de Rastreabilidade](docs/rastreabilidade.md) — Ligação inicial entre requisitos e casos de uso (`Requisito → Caso de Uso`) para análise de impacto.
* [Requisitos Rejeitados da IA](docs/requisitos_rejeitados.md) — Registo fundamentado de pelo menos 5 propostas da IA descartadas ou reescritas pelo grupo.

### E3 & E4 — Design, Testes e Sistema *(fases seguintes)*
* Arquitetura e Registos de Decisão (ADRs) — *a disponibilizar na E3.*
* Diagramas UML (Classes, Sequência e Estados) e Plano de Testes — *a disponibilizar na E3.*
* Registo de Defeitos da IA e Diário de Engenharia — *a disponibilizar na E4.*

---

## Declaração de Utilização de Ferramentas de IA

Em conformidade com as regras de integridade académica da Unidade Curricular, declaram-se as ferramentas de Inteligência Artificial utilizadas pelo grupo. Durante as fases de especificação e construção, a equipa alterna entre **GitHub Copilot**, **Gemini** e **Claude** consoante os limites gratuitos de utilização (*tokens*) de cada plataforma, mantendo o mesmo processo de auditoria e validação humana em todas elas:

| Ferramenta | Licenciamento | Finalidade e Forma de Utilização | Validação pelo Grupo |
| :--- | :--- | :--- | :--- |
| **Gemini / ChatGPT** | Gratuito | Apoio na estruturação de artefactos Markdown, refinamento de histórias INVEST, rascunho de requisitos e apoio na geração de código e testes durante a construção (em rotação por limite de *tokens*). | Confronto com os stakeholders, rejeição/reescrita de requisitos vagos (registados em `requisitos_rejeitados.md`), inspeção via `git diff` e revisão humana. |
| **Claude** | Gratuito | Apoio na análise de requisitos, estruturação de diagramas textuais (Mermaid/PlantUML) e geração assistida de código e testes unitários nos Sprints (em alternativa ao Copilot e ao Gemini consoante disponibilidade de *tokens*). | Execução prévia de casos de teste (TDD), verificação de dependências e lógica gerada, inspeção via `git diff` e aprovação por *Pull Request*. |
| **GitHub Copilot** | Gratuito (GitHub Education) | Sugestão de mensagens de *commit*, apoio na escrita de testes automatizados e geração assistida de código integrada no editor durante os Sprints de construção. | Escrita prévia de casos de teste (TDD), revisão humana linha a linha, inspeção via `git diff` e aprovação obrigatória por *Pull Request*. |

---

## Stack Tecnológica e Execução *(A preencher na E3 / E4)*

* **Linguagem / Framework:** *A definir na E3.*
* **Base de Dados:** *A definir na E3.*
* **Framework de Testes:** *A definir na E3.*
* **Instruções de Instalação e Execução:** *Serão adicionadas na E4 após o início da fase de construção.*