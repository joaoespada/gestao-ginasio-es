# Casos de Utilização — Sistema de Gestão de Ginásio

Modelação conceptual comportamental em **UML** (diagrama em texto **PlantUML** e especificação estruturada) dos **5 casos de utilização principais** do sistema, derivados dos intervenientes e requisitos definidos em `docs/stakeholders.md` e `docs/requisitos.md`.

---

## 1. Atores do Sistema

* **Rececionista:** Ator interno responsável pelo registo de membros, gestão de estados de subscrição e registo presencial de entradas (check-in) e saídas (check-out).
* **Gestor do Ginásio:** Ator interno responsável por configurar tipologias de planos com limites horários, definir a capacidade máxima global e monitorizar a lotação em tempo real.
* **Personal Trainer:** Ator interno responsável por agendar sessões de aulas de grupo no mapa semanal e definir a lotação máxima das salas.
* **Membro:** Ator externo (utilizador final) que consulta o mapa semanal, efetua e cancela reservas de aulas, entra em listas de espera e consulta o seu histórico de presenças.

---

## 2. Diagrama de Casos de Utilização (PlantUML)

plantuml
@startuml
left to right direction

actor "Rececionista" as Rec
actor "Gestor do Ginásio" as Gestor
actor "Personal Trainer" as PT
actor "Membro" as Membro

rectangle "Sistema de Gestão de Ginásio" {
  usecase "UC01: Gerir Membros e Subscrições" as UC01
  usecase "UC02: Configurar Planos e Lotação Global" as UC02
  usecase "UC03: Registar Acessos (Check-in / Check-out)" as UC03
  usecase "UC04: Gerir Sessões de Aulas de Grupo" as UC04
  usecase "UC05: Reservar e Gerir Aulas de Grupo" as UC05
}

Rec -- UC01
Rec -- UC03
Gestor -- UC02
PT -- UC04
Membro -- UC05
Membro -- UC03 : <<consulta histórico>>
@enduml


---

## 3. Especificação Detalhada dos Casos de Utilização

### UC01 — Gerir Membros e Subscrições
* **Objetivo:** Registar novos membros com plano associado e atualizar o estado da subscrição (Ativo/Suspenso) conforme a regularização de mensalidades.
* **Atores:** Rececionista (ator principal).
* **Pré-condições:** O Rececionista encontra-se autenticado no sistema e existe pelo menos uma tipologia de plano configurada.
* **Fluxo Principal:**
  1. O Rececionista seleciona a opção de registar um novo membro.
  2. O sistema apresenta o formulário de adesão com os campos obrigatórios (nome fictício, NIF fictício, contacto e tipologia de plano).
  3. O Rececionista preenche os dados, seleciona o plano de adesão e confirma o registo.
  4. O sistema valida a unicidade do NIF fictício, cria a ficha do membro com estado "Ativo" e confirma a operação.
* **Fluxos Alternativos:**
  * **3a. Campos obrigatórios em falta ou NIF duplicado:** O sistema bloqueia a gravação, assinala o erro específico e mantém os dados no formulário para correção.
  * **1a. Alteração de estado de subscrição existente:** O Rececionista pesquisa um membro registado, altera o estado entre "Ativo" e "Suspenso" e guarda; o sistema atualiza imediatamente as permissões de acesso e reserva desse membro.
* **Pós-condições:** O membro fica registado no sistema ou tem o seu estado de subscrição atualizado para efeitos de validação de check-in e reservas.
* **Requisitos Relacionados:** `RF01`, `RF02`, `RNF04`.

---

### UC02 — Configurar Planos e Lotação Global
* **Objetivo:** Definir as tipologias de planos de adesão (com restrições horárias e acesso a aulas), configurar a capacidade máxima global do espaço e monitorizar a ocupação em tempo real.
* **Atores:** Gestor do Ginásio (ator principal); Rececionista (ator secundário na consulta de ocupação).
* **Pré-condições:** O Gestor do Ginásio encontra-se autenticado no sistema.
* **Fluxo Principal:**
  1. O Gestor acede à área de configuração de planos e regras operacionais.
  2. O Gestor cria ou edita um plano indicando nome, valor mensal simulado, faixa horária permitida (hora de início e fim) e inclusão de aulas de grupo.
  3. O sistema valida que a hora de início é anterior à hora de fim e guarda a tipologia de plano.
  4. O Gestor consulta o painel de ocupação em tempo real, onde o sistema apresenta o número de membros presentes e a percentagem face à capacidade máxima global configurada.
* **Fluxos Alternativos:**
  * **2a. Faixa horária inválida (hora de fim anterior ou igual à de início):** O sistema recusa a gravação do plano e solicita a correção do intervalo horário.
  * **4a. Atualização da capacidade máxima global:** O Gestor altera o limite máximo de lotação simultânea do ginásio; o sistema aplica o novo limite às validações de check-in seguintes.
* **Pós-condições:** As regras horárias dos planos e o limite global de lotação ficam ativos e disponíveis para validação operacional.
* **Requisitos Relacionados:** `RF03`, `RF07`, `RF08`, `RNF04`

### UC03 — Registar Acessos (Check-in / Check-out)
* **Objetivo:** Validar a elegibilidade de entrada de um membro (estado ativo, horário do plano e lotação global), registar entradas/saídas ao balcão e permitir a consulta do histórico de presenças.
* **Atores:** Rececionista (ator principal); Membro (ator secundário na consulta do próprio histórico).
* **Pré-condições:** O Rececionista está autenticado e o membro possui ficha registada no sistema.
* **Fluxo Principal:**
  1. O Rececionista introduz o identificador do membro para registar a entrada (check-in).
  2. O sistema verifica se a subscrição do membro está no estado "Ativo", se a hora atual respeita a faixa horária do plano subscrito e se a lotação atual do ginásio é inferior à capacidade máxima global.
  3. O sistema regista o check-in com data e hora atuais, incrementa a lotação atual do ginásio em 1 unidade e confirma a entrada.
  4. À saída, o Rececionista seleciona o membro com entrada aberta e regista o check-out; o sistema grava a hora de saída e decrementa a lotação atual em 1 unidade.
* **Fluxos Alternativos:**
  * **2a. Subscrição no estado "Suspenso":** O sistema recusa a entrada e exibe mensagem a indicar subscrição inativa.
  * **2b. Hora atual fora da faixa horária do plano (ex.: plano Off-Peak após as 17h00):** O sistema recusa a entrada e informa o limite horário do plano.
  * **2c. Lotação máxima global atingida:** O sistema recusa a entrada e informa que o ginásio atingiu a capacidade máxima.
  * **1a. Consulta de histórico de presenças:** O Membro ou o Rececionista acede ao histórico do cliente e o sistema apresenta os registos de entrada/saída dos últimos 90 dias por ordem cronológica inversa.
* **Pós-condições:** O registo de acesso fica gravado e o contador de lotação atual reflete o número exato de membros presentes no espaço.
* **Requisitos Relacionados:** `RF04`, `RF05`, `RF06`, `RF08`, `RNF01`, `RNF04`.

---

### UC04 — Gerir Sessões de Aulas de Grupo
* **Objetivo:** Agendar sessões de aulas de grupo no mapa semanal definindo modalidade, horário, duração, sala e lotação máxima.
* **Atores:** Personal Trainer (ator principal).
* **Pré-condições:** O Personal Trainer encontra-se autenticado no sistema.
* **Fluxo Principal:**
  1. O Personal Trainer seleciona a opção para agendar uma nova sessão de aula de grupo no mapa semanal.
  2. O Personal Trainer indica o nome da modalidade, data, hora de início, duração em minutos, sala e lotação máxima de participantes.
  3. O sistema valida os dados introduzidos (lotação superior a zero e campos obrigatórios preenchidos).
  4. O sistema publica a sessão no mapa semanal com todas as vagas disponíveis para reserva pelos membros.
* **Fluxos Alternativos:**
  * **3a. Dados inválidos ou lotação nula/negativa:** O sistema impede a criação da sessão e assinala os campos inválidos para correção.
* **Pós-condições:** A sessão de aula de grupo fica visível no mapa semanal para consulta e reserva dentro da janela permitida.
* **Requisitos Relacionados:** `RF09`, `RNF04`.

---

### UC05 — Reservar e Gerir Aulas de Grupo
* **Objetivo:** Permitir ao membro reservar vagas em aulas de grupo dentro da janela de 48 horas, entrar em lista de espera (FIFO) quando esgotadas e cancelar reservas com promoção automática da fila.
* **Atores:** Membro (ator principal).
* **Pré-condições:** O Membro está autenticado, possui subscrição "Ativa" com acesso a aulas de grupo e existem sessões publicadas no mapa semanal.
* **Fluxo Principal:**
  1. O Membro consulta o mapa semanal de aulas de grupo e seleciona uma sessão futura.
  2. O sistema verifica que faltam 48 horas ou menos para o início da aula, que o membro ainda não está inscrito e que existem vagas livres abaixo da lotação máxima.
  3. O Membro confirma a reserva; o sistema regista a inscrição, decrementa as vagas disponíveis em 1 unidade e confirma o agendamento.
* **Fluxos Alternativos:**
  * **2a. Antecedência superior a 48 horas:** O sistema bloqueia a reserva e informa que as inscrições apenas abrem 48 horas antes do início da aula.
  * **2b. Membro já inscrito na mesma sessão:** O sistema recusa o pedido duplicado e informa que o membro já tem vaga garantida.
  * **2c. Aula esgotada (lotação máxima atingida):** O sistema apresenta a opção de lista de espera; caso o Membro aceite, adiciona-o ao fim da fila (ordem FIFO) e apresenta a sua posição atual.
  * **1a. Cancelamento de reserva e promoção automática:** O Membro solicita o cancelamento de uma reserva confirmada faltando pelo menos 2 horas para o início da aula; o sistema anula a reserva e promove automaticamente o 1.º elemento da lista de espera para "Inscrito". Caso faltem menos de 2 horas, o sistema bloqueia o cancelamento.
* **Pós-condições:** A inscrição ou posição em lista de espera fica registada de forma consistente, respeitando estritamente a lotação máxima da sala mesmo sob pedidos simultâneos.
* **Requisitos Relacionados:** `RF10`, `RF11`, `RF12`, `RNF01`, `RNF02`, `RNF04`.
