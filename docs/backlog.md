# Product Backlog

## Product Goal
Disponibilizar uma aplicação web fiável de gestão operacional de ginásio que automatize a adesão de membros, a validação de acessos por plano com limites horários e o agendamento de aulas de grupo com controlo rigoroso de lotação e listas de espera.

---

## Lista Priorizada de Histórias de Utilizador

*Escala de estimativa relativa (T-Shirt Sizing / Story Points): **P** = Pequena (2 SP) | **M** = Média (5 SP) | **G** = Grande (8 SP).*

| ID | História | Prioridade | Estimativa | Critérios |
| :--- | :--- | :--- | :--- | :--- |
| **H1** | Como Rececionista, quero registar um novo membro  e associar-lhe um plano de adesão, para que o cliente fique habilitado a frequentar o ginásio. | Must | M (5 SP) | 3, escritos |
| **H2** | Como Rececionista, quero registar o check-in de um membro pelo seu identificador, para que o sistema valide se a subscrição está ativa e dentro do horário do plano. | Must | M (5 SP) | 3, escritos |
| **H3** | Como Membro, quero reservar lugar numa aula de grupo disponível dentro das 48 horas anteriores ao início, para que garanta a minha vaga dentro da lotação máxima da sala. | Must | M (5 SP) | 3, escritos |
| **H4** | Como Membro, quero entrar na lista de espera (FIFO) de uma aula esgotada, para que seja inscrito automaticamente caso outro membro cancele a reserva. | Must | G (8 SP) | 2, escritos |
| **H5** | Como Membro, quero cancelar a minha reserva numa aula de grupo até 2 horas antes do início, para que a vaga fique disponível para outros membros. | Must | P (2 SP) | 2, escritos |
| **H6** | Como Rececionista, quero alterar o estado de subscrição de um membro (Ativo ou Suspenso), para que o controlo de acessos reflita a regularização de pagamentos simulados. | Must | P (2 SP) | 2, escritos |
| **H7** | Como Gestor do Ginásio, quero configurar tipologias de planos de adesão com faixas horárias permitidas e acesso a aulas, para que os limites de cada plano sejam aplicados automaticamente. | Should | M (5 SP) | 2, escritos |
| **H8** | Como Personal Trainer, quero criar uma sessão de aula de grupo no mapa semanal com sala e lotação máxima, para que os membros se possam inscrever. | Should | P (2 SP) | 2, escritos |
| **H9** | Como Gestor do Ginásio, quero consultar o número de membros atualmente dentro do ginásio e bloquear entradas acima da lotação máxima global, para que possa monitorizar a ocupação em tempo real. | Should | P (2 SP) | 2, escritos |
| **H10** | Como Rececionista, quero registar o check-out de um membro, para que a lotação atual do ginásio seja atualizada corretamente. | Should | P (2 SP) | 2, escritos |
| **H11** | Como Membro, quero consultar as minhas reservas ativas e a minha posição em listas de espera, para que possa gerir os meus treinos semanais. | Could | P (2 SP) | 2, escritos |
| **H12** | Como Membro, quero consultar o meu histórico de presenças (check-in e check-out) dos últimos 90 dias, para que possa acompanhar a minha frequência de treino. | Could | P (2 SP) | 2, escritos |

---

## Critérios de Aceitação

### H1 — Registo de Membro e Associação de Plano
* **Critério 1 (Sucesso):** Dado que estou autenticado como Rececionista e preencho todos os dados obrigatórios de um novo membro (nome fictício, NIF fictício `999999990`, contacto e plano "Livre Trânsito"), quando submeto o formulário de registo, então o membro é criado com o estado "Ativo" e associado ao plano selecionado.
* **Critério 2 (Validação de dados):** Dado que estou a registar um novo membro e deixo o campo de plano de adesão ou NIF por preencher, quando tento guardar o registo, então o sistema recusa a gravação e indica os campos obrigatórios em falta.
* **Critério 3 (Regra de negócio — unicidade):** Dado que já existe um membro registado com o NIF fictício `999999990`, quando tento criar um novo membro com o mesmo NIF, então o sistema impede a duplicação e apresenta uma mensagem de erro informativa.

### H2 — Check-in e Validação de Acesso por Plano
* **Critério 1 (Acesso autorizado):** Dado que um Membro tem o estado "Ativo" com plano "Off-Peak" (válido das 07h00 às 17h00), quando o Rececionista regista o seu check-in às 10h30, então o sistema autoriza a entrada, regista a hora de check-in e incrementa a lotação atual do ginásio em 1.
* **Critério 2 (Regra de negócio — restrição horária):** Dado que um Membro tem o estado "Ativo" com plano "Off-Peak" (07h00–17h00), quando o Rececionista tenta registar o check-in às 18h30, então o sistema recusa a entrada e informa que o horário está fora dos limites do plano subscrito.
* **Critério 3 (Regra de negócio — subscrição inativa):** Dado que um Membro tem a subscrição no estado "Suspenso", quando o Rececionista tenta registar o seu check-in, então o sistema recusa a entrada e indica que a subscrição não se encontra ativa.

### H3 — Reserva de Aula de Grupo com Controlo de Lotação e Janela de 48h
* **Critério 1 (Reserva com vagas):** Dado que sou um Membro com subscrição "Ativa", faltam 24 horas para o início da aula de "Indoor Cycling" e existem 14 inscritos para uma lotação máxima de 15, quando confirmo a reserva, então a minha inscrição fica confirmada e o número de inscritos passa para 15.
* **Critério 2 (Regra de negócio — janela de antecedência):** Dado que faltam 50 horas para o início de uma aula de grupo, quando tento efetuar a reserva, então o sistema recusa o pedido e informa que as reservas apenas abrem 48 horas antes da sessão.
* **Critério 3 (Regra de negócio — prevenção de duplicados):** Dado que já tenho uma inscrição confirmada numa sessão de aula de grupo, quando tento reservar novamente a mesma sessão, então o sistema recusa o pedido e informa que já estou inscrito.

### H4 — Lista de Espera e Promoção Automática
* **Critério 1 (Entrada na fila):** Dado que uma aula de grupo atingiu a lotação máxima de 15 inscritos e tem 1 membro em espera, quando um novo Membro elegível solicita entrada na lista de espera, então o sistema regista-o na 2.ª posição (ordem FIFO).
* **Critério 2 (Promoção automática):** Dado que um Membro ocupa a 1.ª posição da lista de espera de uma aula lotada, quando um membro inscrito cancela a reserva dentro do prazo permitido, então o primeiro elemento da fila passa automaticamente a "Inscrito" sem ultrapassar a lotação da sala.

### H5 — Cancelamento de Reserva de Aula
* **Critério 1 (Cancelamento válido):** Dado que tenho uma reserva confirmada numa aula que começa dentro de 4 horas, quando solicito o cancelamento, então a reserva é anulada e a vaga é libertada (ou atribuída ao primeiro elemento da lista de espera).
* **Critério 2 (Bloqueio por antecedência mínima):** Dado que faltam menos de 2 horas para o início da aula, quando tento cancelar a reserva, então o sistema impede o cancelamento e informa que o prazo limite já foi ultrapassado.

### H6 — Gestão de Estado de Subscrição
* **Critério 1 (Suspensão):** Dado que um Membro possui subscrição "Ativa", quando o Rececionista altera o seu estado para "Suspenso", então o sistema bloqueia de imediato novos check-ins e novas reservas desse membro.
* **Critério 2 (Reativação):** Dado que um Membro possui subscrição "Suspensa", quando o Rececionista altera o seu estado para "Ativo", então o membro volta a poder efetuar check-in e reservar aulas.

### H7 — Configuração de Tipologias de Planos com Limites
* **Critério 1 (Criação de plano restrito):** Dado que estou autenticado como Gestor do Ginásio, quando crio o plano "Off-Peak" com horário permitido entre as 07h00 e as 17h00 e acesso incluído a aulas de grupo, então o plano fica disponível para atribuição a membros.
* **Critério 2 (Validação de faixa horária):** Dado que tento guardar um plano cuja hora de fim é anterior ou igual à hora de início, quando submeto o formulário, então o sistema recusa a gravação e solicita uma faixa horária válida.

### H8 — Criação de Sessão de Aula de Grupo no Mapa Semanal
* **Critério 1 (Agendamento válido):** Dado que estou autenticado como Personal Trainer e preencho modalidade, data, hora, duração, sala e lotação máxima (15 lugares), quando submeto a sessão, então a aula fica visível no mapa semanal para reserva.
* **Critério 2 (Validação de lotação):** Dado que indico uma lotação máxima igual ou inferior a zero, quando tento criar a sessão, então o sistema recusa o agendamento.

### H9 — Controlo de Lotação Global em Tempo Real
* **Critério 1 (Consulta de ocupação):** Dado que a capacidade máxima global do ginásio é de 100 pessoas e existem 25 membros presentes, quando o Gestor consulta o painel de lotação, então o sistema exibe "25 / 100 membros presentes (25%)".
* **Critério 2 (Bloqueio por lotação máxima):** Dado que existem 100 membros com check-in aberto (100% da capacidade), quando o Rececionista tenta registar a entrada do 101.º membro, então o sistema recusa o check-in.

### H10 — Registo de Check-out
* **Critério 1 (Saída válida):** Dado que um Membro tem um check-in aberto e a lotação atual é de 42 pessoas, quando o Rececionista regista o seu check-out, então a hora de saída é gravada e a lotação passa para 41 pessoas.
* **Critério 2 (Check-out sem entrada aberta):** Dado que um Membro não possui check-in aberto, quando o Rececionista tenta registar a sua saída, então o sistema apresenta uma mensagem de erro informativa.

### H11 — Consulta de Reservas e Posição em Lista de Espera
* **Critério 1 (Listagem):** Dado que sou um Membro com 2 reservas confirmadas e 1 inscrição em lista de espera, quando acedo à minha agenda semanal, então o sistema exibe as 2 aulas confirmadas e a minha posição atual na fila da 3.ª aula.
* **Critério 2 (Sem reservas):** Dado que não tenho reservas nem inscrições em lista de espera, quando acedo à minha agenda, então o sistema apresenta uma mensagem indicando ausência de agendamentos futuros.

### H12 — Consulta de Histórico de Presenças
* **Critério 1 (Registos nos últimos 90 dias):** Dado que efetuei 3 visitas ao ginásio nos últimos 30 dias, quando consulto o meu histórico de presenças, então o sistema lista as 3 visitas por ordem cronológica inversa com data, hora de entrada e hora de saída.
* **Critério 2 (Filtro temporal):** Dado que possuo um registo com mais de 90 dias, quando consulto o histórico padrão, então esse registo antigo não é apresentado na vista dos últimos 90 dias.