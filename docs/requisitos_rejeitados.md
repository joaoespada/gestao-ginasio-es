# Registo de Requisitos Propostos pela IA Rejeitados ou Reescritos

Em conformidade com as regras da Unidade Curricular de Engenharia de Software (E2), documentam-se abaixo as propostas iniciais geradas por assistentes de Inteligência Artificial (Gemini / ChatGPT) que foram **rejeitadas** ou **reescritas** pelo grupo após análise crítica face ao âmbito do projeto (`visao_e_ambito.md`), aos interesses dos intervenientes (`stakeholders.md`) e aos critérios de qualidade da norma IEEE 830.

---

## Contexto da Interação com a IA
* **Ferramenta utilizada:** Gemini (versão gratuita)
* **Prompt inicial submetido:** *"Gera uma lista de requisitos funcionais e não funcionais para um sistema web de gestão de um ginásio com controlo de acessos e aulas de grupo."*
* **Análise geral do resultado:** A IA gerou uma lista genérica típica de sistemas comerciais completos, incluindo integração com hardware físico, processamento financeiro real, funcionalidades fora do âmbito definido pelo grupo e requisitos formulados com adjetivos subjetivos e detalhes de arquitetura misturados.

---

## Lista de Propostas Rejeitadas ou Reescritas

### 1. Integração Física com Torniquetes e Leitores Biométricos
* **Proposta original da IA:** *"O sistema deve integrar com os torniquetes da receção através de leitor de impressão digital ou cartão RFID para desbloquear fisicamente a passagem após o check-in."*
* **Problema identificado:** Viola diretamente a **Exclusão 1** definida na secção *Âmbito do Produto* de `docs/visao_e_ambito.md`. O projeto académico não contempla integração com hardware físico ou catracas, uma vez que não existem equipamentos físicos disponíveis para testes e a validação de entrada deve ser simulada por software através do identificador do membro.
* **Decisão do grupo:** **Rejeitado definitivamente.** Substituído pela validação lógica via software especificada no **RF05** (*Registo e Validação de Check-in*).

---

### 2. Processamento Real de Pagamentos via MB WAY e Cartão de Crédito
* **Proposta original da IA:** *"O sistema deve permitir aos membros pagar as suas mensalidades online através de integração com MB WAY, referência Multibanco e cartão de crédito (Stripe), emitindo recibos fiscais automaticamente."*
* **Problema identificado:** Viola a **Exclusão 2** de `docs/visao_e_ambito.md` (*Processamento real de pagamentos bancários*), introduzindo dependências externas complexas, certificação financeira e requisitos fiscais fora dos objetivos pedagógicos da UC.
* **Decisão do grupo:** **Rejeitado definitivamente.** O controlo financeiro mantém-se simulado através da alteração manual do estado da subscrição pelo Rececionista ("Ativo" vs. "Suspenso"), conforme especificado no **RF02**.

---

### 3. Reserva de Aulas de Grupo com 30 Dias de Antecedência
* **Proposta original da IA:** *"O sistema deve permitir que os membros reservem aulas de grupo no calendário mensal com até 30 dias de antecedência para planearem os seus treinos."*
* **Problema identificado:** A IA desconhece as regras de negócio específicas negociadas entre os *stakeholders* do projeto. Na secção 4 de `docs/stakeholders.md` (*Conflito Previsível entre Stakeholders*), o grupo estabeleceu que permitir reservas com várias semanas de antecedência provoca elevadas taxas de *no-show* (ausências sem cancelamento) e bloqueia vagas injustamente.
* **Decisão do grupo:** **Rejeitado e substituído.** A janela de reserva foi limitada a **48 horas antes do início da aula**, combinada com o mecanismo de lista de espera automática, conforme formalizado no **RF10**.

---

### 4. Aplicação Móvel Nativa para iOS e Android com Notificações Push
* **Proposta original da IA:** *"O sistema deve disponibilizar aplicações móveis nativas para iOS e Android com envio de notificações push quando um membro sai da lista de espera."*
* **Problema identificado:** Contraria a **Exclusão 4** de `docs/visao_e_ambito.md` (*Aplicação móvel nativa*), que restringe o desenvolvimento a uma **aplicação web responsiva**. Desenvolver duas aplicações nativas duplicaria o esforço de construção nos dois Sprints de janeiro sem acrescentar valor ao núcleo lógico exigido.
* **Decisão do grupo:** **Rejeitado definitivamente.** A consulta do estado da reserva e da posição na lista de espera é assegurada diretamente na aplicação web responsiva (**RF11** e **RF12**).

---

### 5. Requisito Composto e Vago de Desempenho e Disponibilidade
* **Proposta original da IA:** *"A aplicação deve ter uma interface rápida, intuitiva e amigável, garantindo que o sistema está sempre disponível para os utilizadores."*
* **Problema identificado:** Apresenta três falhas graves de engenharia de requisitos identificadas na Sessão 5:
  1. Utiliza palavras vagas e inverificáveis (*"rápida"*, *"intuitiva"*, *"amigável"*), tornando impossível escrever um caso de teste objetivo.
  2. Exige disponibilidade absoluta (*"sempre disponível"* = 100%), o que é tecnicamente inviável e ignora janelas de manutenção.
  3. Mistura propriedades distintas (usabilidade, desempenho e disponibilidade) numa única frase.
* **Decisão do grupo:** **Reescrito e decomposto.** Separado em requisitos não funcionais independentes e mensuráveis: **RNF01** (tempo de resposta inferior a 2 segundos no percentil 95 com 50 utilizadores simultâneos) e **RNF03** (disponibilidade de 99,5% entre as 07h00 e as 23h00, excluindo manutenções avisadas com 48h).

---

### 6. Mistura de Especificação de Requisitos com Desenho Técnico
* **Proposta original da IA:** *"O sistema deve guardar os registos de entrada dos membros numa tabela `checkins` em base de dados MySQL através de um endpoint REST `POST /api/v1/checkins`."*
* **Problema identificado:** Viola o princípio fundamental da Engenharia de Requisitos (norma IEEE 830 / Sessão 5) de separar **"o que o sistema deve fazer"** (domínio do problema/especificação) de **"como será implementado"** (domínio do desenho/arquitetura, reservado para a entrega E3). Impor motor de base de dados ou rotas de API nesta fase restringe prematuramente as decisões arquiteturais (ADRs).
* **Decisão do grupo:** **Reescrito.** Removidos todos os detalhes de implementação (MySQL, REST, URI) e reformulado como comportamento funcional verificável no **RF05** (*Registo e Validação de Check-in*).