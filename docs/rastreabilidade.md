# Matriz de Rastreabilidade de Requisitos

Esta matriz estabelece a ligação entre os requisitos especificados em `docs/requisitos.md` e os casos de uso modelados em `docs/casos_de_uso.md` (entrega **E2**), permitindo avaliar o impacto de alterações de requisitos. Na entrega **E3**, será expandida com os componentes de arquitetura/desenho e os respetivos casos de teste.

| ID Requisito | Descrição Curta | Tipo | Prioridade | Caso de Uso (E2) | Componente (E3) | Caso de Teste (E3) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **RF01** | Registo de membro e associação de plano | Funcional | Must | **UC01** — Gerir Membros e Planos *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF02** | Alteração de estado de subscrição (Ativo/Suspenso) | Funcional | Must | **UC01** — Gerir Membros e Planos *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF03** | Configuração de tipologias de planos de adesão | Funcional | Should | **UC02** — Configurar Planos e Capacidade *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF04** | Consulta de histórico de acessos do membro (90 dias) | Funcional | Could | **UC03** — Registar Check-in / Check-out *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF05** | Registo e validação de check-in por estado e horário | Funcional | Must | **UC03** — Registar Check-in / Check-out *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF06** | Registo de check-out e atualização da lotação | Funcional | Must | **UC03** — Registar Check-in / Check-out *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF07** | Consulta da lotação atual do ginásio em tempo real | Funcional | Should | **UC04** — Monitorizar Lotação do Espaço *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF08** | Bloqueio de entrada por lotação máxima global | Funcional | Should | **UC03** / **UC04** *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF09** | Criação de sessão de aula de grupo no mapa semanal | Funcional | Must | **UC05** — Agendar Sessão de Aula *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF10** | Reserva de vaga em aula de grupo (janela de 48h) | Funcional | Must | **UC06** — Gerir Reserva e Lista de Espera *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF11** | Inscrição em lista de espera (FIFO) para aulas esgotadas | Funcional | Must | **UC06** — Gerir Reserva e Lista de Espera *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RF12** | Cancelamento de reserva e promoção automática da fila | Funcional | Must | **UC06** — Gerir Reserva e Lista de Espera *(confirmar após Sessão 6)* | *A preencher na E3* | *A preencher na E3* |
| **RNF01** | Desempenho (< 2s no p95 com 50 utilizadores) | Não Funcional | Must | Transversal (**UC03**, **UC06**) | *A preencher na E3* | *A preencher na E3* |
| **RNF02** | Consistência transacional e concorrência nas vagas | Não Funcional | Must | **UC06** — Gerir Reserva e Lista de Espera | *A preencher na E3* | *A preencher na E3* |
| **RNF03** | Disponibilidade operacional mensal de 99,5% | Não Funcional | Should | Transversal (Todos os UC) | *A preencher na E3* | *A preencher na E3* |
| **RNF04** | Controlo de acessos por perfil e dados fictícios (RGPD) | Não Funcional | Must | Transversal (Todos os UC) | *A preencher na E3* | *A preencher na E3* |