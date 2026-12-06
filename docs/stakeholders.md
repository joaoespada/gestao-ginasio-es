# Análise de Stakeholders

## 1. Separação entre Contexto Académico e Produto
Para rigor na engenharia de requisitos, distinguem-se dois planos de intervenientes:
* **Contexto do Projeto Académico:** O **Docente da UC (Prof. André Xavier)** atua como **cliente do projeto académico e avaliador** (definindo restrições pedagógicas, prazos das entregas E1–E4 e regras de uso de IA), enquanto a **Equipa de Engenharia** é responsável pela especificação, desenho, implementação e testes. Nenhum dos dois é utilizador operacional do ginásio.
* **Stakeholders do Produto (Sistema de Gestão de Ginásio):** Representam as funções reais que operam, gerem ou utilizam o sistema no domínio de negócio do ginásio.

---

## 2. Identificação e Classificação dos Stakeholders do Produto
Identificação baseada estritamente nas funções operacionais e de gestão do ginásio:

| Stakeholder (Função Real) | Tipo | Poder / Influência | Interesse | Papel no Sistema |
| :--- | :--- | :--- | :--- | :--- |
| **Gestor do Ginásio** | Interno | Alto | Direto | Define tipologias de planos com limites, regras de negócio, capacidade máxima do espaço e monitoriza a ocupação em tempo real. |
| **Rececionista** | Interno | Médio | Direto | Regista novos membros, gere estados de subscrição (Ativo/Suspenso) e processa entradas (check-in) e saídas (check-out) ao balcão. |
| **Personal Trainer / Instrutor** | Interno | Médio | Direto | Agenda sessões de aulas de grupo no mapa semanal, define a lotação máxima por sala e consulta a lista de inscritos. |
| **Membro / Cliente** | Externo (Utilizador Final) | Médio | Direto | Consulta o mapa semanal, efetua e cancela reservas de aulas, entra em listas de espera e consulta o seu histórico de presenças. |

---

## 3. Matriz Poder-Interesse
Alocação dos intervenientes segundo a sua capacidade de decisão e interesse no sistema:

* **Poder Alto / Interesse Alto (Gerir de Perto):** Gestor do Ginásio (e Docente da UC no plano académico).
* **Poder Baixo / Interesse Alto (Manter Informado):** Rececionistas, Personal Trainers e Membros/Clientes.
* **Poder Alto / Interesse Baixo (Manter Satisfeito):** Entidades reguladoras de proteção de dados (conformidade RGPD / utilização exclusiva de dados fictícios).
* **Poder Baixo / Interesse Baixo (Monitorizar):** Provedores de infraestrutura de alojamento web.

---

## 4. Estratégia de Comunicação

| Interveniente | Canal de Comunicação | Frequência | Linguagem |
| :--- | :--- | :--- | :--- |
| **Gestor do Ginásio** | Sessões de alinhamento e demonstração de incrementos | Por Entrega / Sprint | Negócio / Operacional |
| **Rececionistas, PTs e Membros** | Testes de usabilidade e validação de protótipos | Por Sprint | Operacional / Simples |
| **Docente da UC (Cliente Académico)** | Repositório GitHub (*Issues* / PRs) e checkpoints em aula | Semanal / Por Entrega | Técnica / Académica |
| **Equipa de Engenharia** | GitHub *Branches*, *Pull Requests* e mensagens assíncronas | Contínua | Técnica |

---

## 5. Conflito Previsível entre Stakeholders
* **Conflito Identificado:** **Membros vs. Gestor do Ginásio**
* **Descrição:** Os **Membros** pretendem efetuar reservas de aulas de grupo com várias semanas de antecedência para assegurar lugar na sua rotina. Contudo, o **Gestor do Ginásio** pretende limitar a janela de reserva a 48 horas antes da aula para minimizar a taxa de *no-shows* (ausências sem cancelamento) e evitar que lugares fiquem bloqueados em detrimento de outros membros.
* **Resolução Proposta:** Estabelecer a limitação de reserva a **48 horas antes do início da aula**, combinada com uma **lista de espera automática (FIFO)** e bloqueio de cancelamentos a menos de 2 horas da sessão.