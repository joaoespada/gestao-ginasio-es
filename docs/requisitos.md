# Especificação de Requisitos — Sistema de Gestão de Ginásio

Documento de especificação de requisitos funcionais (RF) e não funcionais (RNF) elaborado segundo boas práticas da norma **IEEE 830 / ISO/IEC/IEEE 29148**, alinhado com o âmbito e os intervenientes definidos na E1.

---

## 1. Requisitos Funcionais (RF)

### Módulo 1: Gestão de Membros e Planos

#### RF01 — Registo de Membro e Associação de Plano
* **Descrição:** O sistema deve permitir ao Rececionista registar um novo membro (nome completo, NIF fictício, contacto telefónico, e-mail) e associá-lo a um plano de adesão ativo.
* **Fonte:** Rececionista / Gestor do Ginásio (`visao_e_ambito.md`)
* **Prioridade:** Must
* **Critério de Aceitação:** Dado que o Rececionista preenche todos os campos obrigatórios de um novo membro com o NIF fictício `999999990` (não registado anteriormente) e seleciona o plano "Off-Peak", quando submete o formulário de registo, então o membro é guardado com o estado "Ativo" e fica vinculado às regras horárias do plano escolhido.

#### RF02 — Alteração de Estado de Subscrição do Membro
* **Descrição:** O sistema deve permitir ao Rececionista alterar o estado da subscrição de um membro entre "Ativo" e "Suspenso" mediante a regularização ou incumprimento da mensalidade.
* **Fonte:** Rececionista (`visao_e_ambito.md`)
* **Prioridade:** Must
* **Critério de Aceitação:** Dado que existe um membro registado com o estado "Ativo", quando o Rececionista altera o seu estado para "Suspenso" e guarda a alteração, então o sistema atualiza imediatamente o perfil do membro e passa a bloquear novos check-ins e novas reservas de aulas desse membro.

#### RF03 — Configuração de Tipologias de Planos de Adesão
* **Descrição:** O sistema deve permitir ao Gestor do Ginásio criar e editar tipologias de planos de adesão, definindo o nome do plano, o valor mensal simulado, a faixa horária permitida (hora de início e hora de fim) e o acesso incluído a aulas de grupo.
* **Fonte:** Gestor do Ginásio (`visao_e_ambito.md`)
* **Prioridade:** Should
* **Critério de Aceitação:** Dado que o Gestor do Ginásio define um novo plano denominado "Off-Peak" com horário permitido entre as 07h00 e as 17h00 e acesso a aulas de grupo incluído, quando guarda o plano, então esse plano fica disponível para associação a novos ou existentes membros.

#### RF04 — Consulta de Histórico de Acessos do Membro
* **Descrição:** O sistema deve permitir ao Membro e ao Rececionista consultar o histórico cronológico de entradas (check-in) e saídas (check-out) efetuadas pelo membro nos últimos 90 dias.
* **Fonte:** Membro / Cliente (`visao_e_ambito.md`)
* **Prioridade:** Could
* **Critério de Aceitação:** Dado que o Membro "Ana Sousa" efetuou 3 entradas nos últimos 30 dias, quando acede à sua área de histórico de acessos, então o sistema apresenta os 3 registos ordenados do mais recente para o mais antigo com data, hora de entrada e hora de saída.

---

### Módulo 2: Controlo de Acessos e Lotação do Espaço

#### RF05 — Registo e Validação de Check-in
* **Descrição:** O sistema deve validar o identificador do membro no momento do check-in, autorizando a entrada apenas se a subscrição estiver no estado "Ativo" e se a hora atual estiver dentro da faixa horária permitida pelo seu plano, permitindo assim ao Rececionista registar a entrada (Check-in) desse membro, incrementando a lotação atual em 1.
* **Fonte:** Rececionista / Gestor do Ginásio (`visao_e_ambito.md`)
* **Prioridade:** Must
* **Critério de Aceitação:** Dado que o Membro "Ana Sousa" possui subscrição "Ativa" no plano "Off-Peak" (07h00–17h00), quando o Rececionista submete o seu check-in às 18h15, então o sistema recusa a entrada, não incrementa a lotação do ginásio e apresenta a mensagem "Acesso recusado: horário fora dos limites do plano Off-Peak".

#### RF06 — Registo de Check-out de Membro
* **Descrição:** O sistema deve permitir ao Rececionista registar a saída (check-out) de um membro que se encontre atualmente dentro do ginásio, registando a hora de saída e decrementando a lotação atual em 1 unidade.
* **Fonte:** Rececionista (`visao_e_ambito.md`)
* **Prioridade:** Must
* **Critério de Aceitação:** Dado que um membro tem um check-in aberto sem check-out registado e a lotação atual do ginásio é de 42 pessoas, quando o Rececionista regista o check-out desse membro, então o registo de acesso é fechado com a hora atual e a lotação atual passa para 41 pessoas.

#### RF07 — Consulta da Lotação Atual do Ginásio em Tempo Real
* **Descrição:** O sistema deve disponibilizar ao Gestor do Ginásio e ao Rececionista um indicador atualizado com o número total de membros presentes no ginásio e a percentagem de ocupação face à capacidade máxima global do espaço.
* **Fonte:** Gestor do Ginásio (`visao_e_ambito.md`)
* **Prioridade:** Should
* **Critério de Aceitação:** Dado que a capacidade máxima global do ginásio está definida em 100 pessoas e existem 25 membros com check-in ativo, quando o Gestor consulta o painel de ocupação, então o sistema exibe "25 / 100 membros presentes (25% de ocupação)".

#### RF08 — Bloqueio de Entrada por Lotação Máxima Global Atingida
* **Descrição:** O sistema deve impedir novos check-ins sempre que o número de membros atualmente dentro do ginásio atingir a capacidade máxima global configurada pelo Gestor.
* **Fonte:** Gestor do Ginásio (`visao_e_ambito.md`)
* **Prioridade:** Should
* **Critério de Aceitação:** Dado que a capacidade máxima global do ginásio é de 100 pessoas e já existem 100 membros com check-in ativo, quando o Rececionista tenta registar o check-in do 101.º membro (mesmo com plano "Ativo"), então o sistema recusa a entrada e informa que a lotação máxima global do ginásio foi atingida.

---

### Módulo 3: Aulas de Grupo e Listas de Espera

#### RF09 — Criação de Sessão de Aula de Grupo no Mapa Semanal
- **Descrição:** O sistema deve permitir ao Personal Trainer agendar uma sessão de aula de grupo no mapa semanal, especificando o nome da modalidade, data, hora de início, duração em minutos, sala e lotação máxima de participantes.
- **Fonte:** Personal Trainer (`visao_e_ambito.md`)
- **Prioridade:** Must
- **Critério de Aceitação:** Dado que a Personal Trainer "Sara Martins" preenche uma nova sessão de "Indoor Cycling" para terça-feira às 18h30, com duração de 45 minutos, na Sala 1 e lotação máxima de 15 vagas, quando submete o agendamento, então a aula fica visível no mapa semanal para reserva pelos membros.

#### RF10 — Reserva de Vaga em Aula de Grupo com Janela de 48 Horas
- **Descrição:** O sistema deve permitir a um Membro com subscrição "Ativa" e plano com acesso a aulas reservar uma vaga numa sessão de aula de grupo, desde que existam vagas disponíveis, o membro ainda não esteja inscrito nessa sessão e faltem 48 horas ou menos para o início da aula.
- **Fonte:** Membro / Gestor do Ginásio (`stakeholders.md` — Resolução de Conflito)
- **Prioridade:** Must
- **Critério de Aceitação:** Dado que faltam 24 horas para o início da aula de "Indoor Cycling" (com 14 inscritos num máximo de 15) e o Membro tem subscrição "Ativa", quando confirma a reserva, então a inscrição fica confirmada e o número de vagas ocupadas passa para 15; se faltarem 50 horas para a aula, o sistema recusa a reserva e indica que as inscrições apenas abrem 48 horas antes do início.

#### RF11 — Inscrição em Lista de Espera para Aulas Esgotadas
- **Descrição:** O sistema deve permitir a um Membro elegível inscrever-se na lista de espera ordenada por ordem de chegada (FIFO) quando a lotação máxima de uma aula de grupo já estiver preenchida.
- **Fonte:** Membro / Gestor do Ginásio (`visao_e_ambito.md`)
- **Prioridade:** Must
- **Critério de Aceitação:** Dado que a aula de "Indoor Cycling" já tem 15 inscritos para 15 vagas e 1 membro na lista de espera, quando um novo Membro elegível solicita entrada na lista de espera, então o sistema adiciona-o na 2.ª posição da fila e apresenta a sua posição atual.

#### RF12 — Cancelamento de Reserva e Promoção Automática da Lista de Espera
- **Descrição:** O sistema deve permitir ao Membro cancelar uma reserva confirmada até 2 horas antes do início da aula, libertando a vaga e promovendo automaticamente o primeiro membro da lista de espera para o estado "Inscrito".
- **Fonte:** Membro / Gestor do Ginásio (`stakeholders.md`)
- **Prioridade:** Must
- **Critério de Aceitação:** Dado que a aula de "Indoor Cycling" das 18h30 está lotada (15/15) e o Membro A ocupa a 1.ª posição da lista de espera, quando um membro inscrito cancela a sua reserva às 16h00 (mais de 2 horas antes), então a reserva cancelada é anulada, o Membro A passa automaticamente a "Inscrito" (mantendo a lotação em 15/15) e sai da lista de espera.

---

## 2. Requisitos Não Funcionais (RNF)

#### RNF01 — Desempenho nas Operações de Balcão e Reserva
- **Origem / Tipo:** Produto — Eficiência / Desempenho
- **Descrição:** O sistema deve processar e devolver a resposta das operações de validação de check-in e de reserva de aula de grupo em menos de 2 segundos, em pelo menos 95% dos pedidos, sob uma carga de até 50 utilizadores em simultâneo.
- **Prioridade:** Must
- **Critério de Verificação:** Execução de teste automatizado de carga simulando 50 pedidos concorrentes de check-in e reserva de aulas, confirmando que o percentil 95 (p95) do tempo de resposta é inferior a 2000 ms.

#### RNF02 — Consistência Transacional e Controlo de Concorrência
- **Origem / Tipo:** Produto — Fiabilidade / Integridade
- **Descrição:** O sistema deve garantir 100% de consistência no controlo de vagas das aulas de grupo, impedindo que pedidos simultâneos para a última vaga disponível ultrapassem a lotação máxima definida para a sala.
- **Prioridade:** Must
- **Critério de Verificação:** Execução de teste de concorrência disparando 10 pedidos simultâneos de reserva quando resta apenas 1 vaga numa aula de 15 lugares, validando que exatamente 1 pedido recebe confirmação e os restantes 9 são encaminhados para a lista de espera (total final estritamente igual a 15 inscritos).

#### RNF03 — Disponibilidade Operacional em Horário de Funcionamento
- **Origem / Tipo:** Produto — Fiabilidade / Disponibilidade
- **Descrição:** O sistema deve manter uma disponibilidade operacional mínima de 99,5% por mês durante o horário de funcionamento do ginásio (das 07h00 às 23h00), excluindo janelas de manutenção programada anunciadas com pelo menos 48 horas de antecedência.
- **Prioridade:** Should
- **Critério de Verificação:** Monitorização contínua de disponibilidade mensal em ambiente de produção/demonstração, confirmando que o tempo total de indisponibilidade não planeada entre as 07h00 e as 23h00 não ultrapassa 2 horas e 24 minutos por mês.

#### RNF04 — Controlo de Acessos e Conformidade com Proteção de Dados (RGPD)
- **Origem / Tipo:** Externo / Organizacional — Segurança e Privacidade
- **Descrição:** O sistema deve restringir o acesso às funcionalidades de gestão e consulta de dados conforme o perfil autenticado (Membro, Rececionista, Personal Trainer, Gestor) e utilizar exclusivamente dados fictícios em todos os ambientes de desenvolvimento, testes e demonstração, garantindo zero exposição de dados pessoais reais.
- **Prioridade:** Must
- **Critério de Verificação:** Execução de testes de autorização verificando que um utilizador autenticado com perfil "Membro" recebe erro de acesso negado ao tentar aceder às rotas/operações de configuração de planos ou alteração de estado de outros membros, e auditoria ao repositório confirmando 0 registos reais.
