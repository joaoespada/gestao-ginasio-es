# Product Backlog



## Product Goal
Disponibilizar uma aplicação web fiável de gestão operacional de ginásio que automatize a adesão de membros, a validação de acessos por plano e o agendamento de aulas de grupo com controlo rigoroso de lotação e listas de espera.

---

## Lista Priorizada de Histórias de Utilizador

| ID | História | Prioridade | Tamanho | Critérios |
| :--- | :--- | :--- | :--- | :--- |
| **H1** | Como Rececionista, quero registar um novo membro e associar-lhe um plano de adesão, para que o cliente fique habilitado a frequentar o ginásio. | Must | M | 3, escritos |
| **H2** | Como Rececionista, quero registar o check-in de um membro pelo seu identificador, para que o sistema valide se a subscrição está ativa e dentro do horário do plano. | Must | M | 3, escritos |
| **H3** | Como Membro, quero reservar lugar numa aula de grupo disponível, para que garanta a minha vaga dentro da lotação máxima da sala. | Must | M | 3, escritos |
| **H4** | Como Membro, quero entrar na lista de espera de uma aula esgotada, para que seja inscrito automaticamente caso outro membro cancele a reserva. | Must | M | Por detalhar |
| **H5** | Como Membro, quero cancelar a minha reserva numa aula de grupo, para que a vaga fique disponível para outros membros. | Must | P | Por detalhar |
| **H6** | Como Personal Trainer, quero criar uma sessão de aula de grupo no mapa semanal com sala e lotação máxima, para que os membros se possam inscrever. | Should | P | Por detalhar |
| **H7** | Como Gestor do Ginásio, quero consultar o número de membros atualmente dentro do ginásio, para que possa monitorizar a lotação do espaço em tempo real. | Should | P | Por detalhar |
| **H8** | Como Rececionista, quero registar o check-out de um membro, para que a lotação atual do ginásio seja atualizada corretamente. | Should | P | Por detalhar |
| **H9** | Como Membro, quero consultar as minhas reservas ativas e a minha posição em listas de espera, para que possa gerir os meus treinos semanais. | Could | P | Por detalhar |
| **H10** | Como Rececionista, quero alterar o estado de subscrição de um membro (Ativo ou Suspenso), para que o controlo de acessos reflita a regularização de pagamentos. | Won't | P | Por detalhar |

---

## Critérios de Aceitação (Histórias Prioritárias)

### H1 — Registo de Membro e Associação de Plano
* **Critério 1 (Sucesso):** Dado que estou autenticado como Rececionista e preencho todos os dados obrigatórios de um novo membro (nome fictício, NIF, contacto e plano "Livre Trânsito"), quando submeto o formulário de registo, então o membro é criado com o estado "Ativo" e associado ao plano selecionado.
* **Critério 2 (Validação de dados):** Dado que estou a registar um novo membro e deixo o campo de plano de adesão ou NIF por preencher, quando tento guardar o registo, então o sistema recusa a gravação e indica os campos obrigatórios em falta.
* **Critério 3 (Regra de negócio — unicidade):** Dado que já existe um membro registado com o NIF "123456789", quando tento criar um novo membro com o mesmo NIF, então o sistema impede a duplicação e apresenta uma mensagem de erro informativa.

### H2 — Check-in e Validação de Acesso por Plano
* **Critério 1 (Acesso autorizado):** Dado que um membro tem o estado "Ativo" com plano "Off-Peak" (válido das 07h00 às 17h00), quando o Rececionista regista o seu check-in às 10h30, então o sistema autoriza a entrada, regista a hora de check-in e incrementa a lotação atual do ginásio em 1.
* **Critério 2 (Regra de negócio — restrição horária):** Dado que um membro tem o estado "Ativo" com plano "Off-Peak" (07h00–17h00), quando o Rececionista tenta registar o check-in às 18h30, então o sistema recusa a entrada e informa que o horário está fora dos limites do plano subscrito.
* **Critério 3 (Regra de negócio — subscrição inativa):** Dado que um membro tem a subscrição no estado "Suspenso", quando o Rececionista tenta registar o seu check-in, então o sistema recusa a entrada e indica que a subscrição não se encontra ativa.

### H3 — Reserva de Aula de Grupo com Controlo de Lotação
* **Critério 1 (Reserva com vagas):** Dado que sou um Membro com subscrição "Ativa" e a aula de "Indoor Cycling" tem 14 inscritos para uma lotação máxima de 15, quando confirmo a reserva na aula, então a minha inscrição fica confirmada e o número de inscritos passa para 15.
* **Critério 2 (Regra de negócio — lotação esgotada):** Dado que a aula de "Indoor Cycling" já atingiu a lotação máxima de 15 inscritos, quando tento efetuar uma reserva direta, então o sistema impede a inscrição direta e apresenta apenas a opção para entrar na lista de espera.
* **Critério 3 (Regra de negócio — prevenção de duplicados):** Dado que já tenho uma inscrição confirmada na aula de "Indoor Cycling" das 18h00, quando tento reservar novamente a mesma aula, então o sistema recusa o pedido e informa que já estou inscrito.