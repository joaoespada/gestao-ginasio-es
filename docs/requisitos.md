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