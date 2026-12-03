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
