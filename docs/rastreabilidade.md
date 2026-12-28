# Matriz de Rastreabilidade de Requisitos

Esta matriz estabelece a ligação entre os requisitos especificados em `docs/requisitos.md`, os casos de utilização modelados em `docs/casos_de_uso.md` (**E2**) e os artefactos de desenho detalhado em `docs/desenho/` (**E3**), permitindo avaliar o impacto de alterações. Na etapa final da **E3**, será concluída com os casos de teste.

| ID Requisito | Descrição Curta | Tipo | Prioridade | Caso de Uso (E2) | Desenho / Componente (E3) | Caso de Teste (E3) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RF01** | Registo de membro e associação de plano | Funcional | Must | **UC01** — Gerir Membros e Subscrições | `classes.md` (`Membro`, `Plano`), `sequencia-UC01.md` | *A preencher no Plano de Testes* |
| **RF02** | Alteração de estado de subscrição (Ativo/Suspenso) | Funcional | Must | **UC01** — Gerir Membros e Subscrições | `classes.md` (`Membro`), `sequencia-UC01.md` | *A preencher no Plano de Testes* |
| **RF03** | Configuração de tipologias de planos com limites | Funcional | Should | **UC02** — Configurar Planos e Lotação Global | `classes.md` (`Plano`), `sequencia-UC02.md` | *A preencher no Plano de Testes* |
| **RF04** | Consulta de histórico de acessos do membro (90 dias) | Funcional | Could | **UC03** — Registar Acessos (Check-in / Check-out) | `classes.md` (`RegistoAcesso`), `sequencia-UC03.md` | *A preencher no Plano de Testes* |
| **RF05** | Registo e validação de check-in por estado e horário | Funcional | Must | **UC03** — Registar Acessos (Check-in / Check-out) | `classes.md` (`Membro`, `Plano`, `RegistoAcesso`), `sequencia-UC03.md` | *A preencher no Plano de Testes* |
| **RF06** | Registo de check-out e atualização da lotação | Funcional | Must | **UC03** — Registar Acessos (Check-in / Check-out) | `classes.md` (`RegistoAcesso`, `Ginasio`), `sequencia-UC03.md` | *A preencher no Plano de Testes* |
| **RF07** | Consulta da lotação atual do ginásio em tempo real | Funcional | Should | **UC02** — Configurar Planos e Lotação Global | `classes.md` (`Ginasio`), `sequencia-UC02.md` | *A preencher no Plano de Testes* |
| **RF08** | Bloqueio de entrada por lotação máxima global | Funcional | Should | **UC02** / **UC03** | `classes.md` (`Ginasio`), `sequencia-UC02.md`, `sequencia-UC03.md` | *A preencher no Plano de Testes* |
| **RF09** | Criação de sessão de aula de grupo no mapa semanal | Funcional | Must | **UC04** — Gerir Sessões de Aulas de Grupo | `classes.md` (`SessaoAula`), `sequencia-UC04.md` | *A preencher no Plano de Testes* |
| **RF10** | Reserva de vaga em aula de grupo (janela de 48h) | Funcional | Must | **UC05** — Reservar e Gerir Aulas de Grupo | `classes.md` (`Membro`, `SessaoAula`, `Reserva`), `sequencia-UC05.md`, `estados-reserva.md` | *A preencher no Plano de Testes* |
| **RF11** | Inscrição em lista de espera (FIFO) para aulas esgotadas | Funcional | Must | **UC05** — Reservar e Gerir Aulas de Grupo | `classes.md` (`SessaoAula`, `Reserva`), `sequencia-UC05.md`, `estados-reserva.md` | *A preencher no Plano de Testes* |
| **RF12** | Cancelamento de reserva e promoção automática da fila | Funcional | Must | **UC05** — Reservar e Gerir Aulas de Grupo | `classes.md` (`SessaoAula`, `Reserva`), `sequencia-UC05.md`, `estados-reserva.md` | *A preencher no Plano de Testes* |
| **RNF01** | Desempenho (< 2s no p95 com 50 utilizadores) | Não Funcional | Must | Transversal (**UC03**, **UC05**) | `sequencia-UC03.md`, `sequencia-UC05.md` | *A preencher no Plano de Testes* |
| **RNF02** | Consistência transacional e concorrência nas vagas | Não Funcional | Must | **UC05** — Reservar e Gerir Aulas de Grupo | `classes.md` (`SessaoAula`, `Reserva`), `sequencia-UC05.md`, `estados-reserva.md` | *A preencher no Plano de Testes* |
| **RNF03** | Disponibilidade operacional mensal de 99,5% | Não Funcional | Should | Transversal (**UC01**–**UC05**) | Transversal (arquitetura e desenho global) | *A preencher no Plano de Testes* |
| **RNF04** | Controlo de acessos por perfil e dados fictícios (RGPD) | Não Funcional | Must | Transversal (**UC01**–**UC05**) | `classes.md` (`Membro`, `Plano`), `sequencia-UC01.md`–`UC05.md` | *A preencher no Plano de Testes* |