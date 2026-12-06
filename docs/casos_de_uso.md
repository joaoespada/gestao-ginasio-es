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