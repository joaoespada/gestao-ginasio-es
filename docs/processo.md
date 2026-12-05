# Escolha do Modelo de Processo

## 1. Modelo Escolhido: Desenvolvimento Iterativo e Incremental

O modelo de processo selecionado para o projeto de Gestão de Ginásio é o **Modelo Iterativo e Incremental** (estruturado com a metodologia ágil Scrum em 2 Sprints curtos).

### Justificação do Contexto do Projeto:

1. **Dimensão e Natureza da Equipa:** A equipa é constituída por 3 alunos a desenvolver um projeto assistido por IA. A IA permite acelerar a produção de código, mas exige ciclos curtos de verificação e refatoração para validar se as funcionalidades cumprem os requisitos de engenharia.
2. **Construção por Incrementos e Organização em Sprints:** Seguindo o calendário revisto da Unidade Curricular (**E2 a 6 de dezembro**, **E3 a 10 de janeiro**, **início do Sprint 1 a 11 de janeiro** e **entrega final E4 a 22 de janeiro**), o sistema será entregue em dois incrementos funcionais curtos durante janeiro (Sprint 1 de 11 a 16 de janeiro; Sprint 2 de 17 a 22 de janeiro). Esta divisão permite implementar e validar primeiro o núcleo administrativo e de controlo de acessos (membros, planos com limites e check-in/check-out), deixando para o segundo incremento as regras de maior risco e concorrência (reservas de aulas de grupo, lotação e promoção automática de listas de espera), bem como a adaptação ao pedido de mudança da aula 11. As revisões frequentes entre os 3 elementos da equipa garantem que o código assistido por IA é testado e validado antes de cada entrega.
3. **Validação Contínua por Testes:** Cada iteração produz uma versão testada e executável do sistema, permitindo validar os casos de teste antes de avançar para a iteração seguinte.

---

## 2. Comparação com Alternativa: Modelo em Cascata Revisto (com Realimentação)

Como modelo alternativo, analisou-se o **Modelo em Cascata Revisto** (*waterfall with feedback loops*).

### Razões de Rejeição do Modelo em Cascata Revisto:

* **Estrutura Baseada em Fases Sequenciais:** Embora o Modelo em Cascata Revisto introduza flexibilidade documental ao permitir regressar a uma fase anterior (por exemplo, voltar ao design após a deteção de erros nos testes), continua a organizar o trabalho em grandes fases sequenciais (Requisitos $\rightarrow$ Design $\rightarrow$ Implementação $\rightarrow$ Testes).
* **Risco de Ciclo de Retrabalho sem Fim:** O desenvolvimento assistido por IA gera código rapidamente, mas pode introduzir alucinações de bibliotecas ou defeitos de lógica. No Cascata Revisto, a ausência de iterações curtas com *Sprints* e *Backlogs* definidos faz com que as correções constantes entre testes e design possam levar o projeto a um ciclo de retrocessos indeterminado ("ciclo sem fim").
* **Diferimento da Entrega Funcional e Ajuste ao Pedido de Mudança:** No Modelo em Cascata Revisto, uma versão executável e integrada de ponta a ponta só fica disponível nas fases finais de testes de sistema. Pelo contrário, o modelo Iterativo e Incremental garante um incremento estável e funcional logo no final do Sprint 1, preparando o sistema para responder com segurança ao Pedido de Mudança estipulado para a Aula 11.

---

## 3. Enquadramento Ágil: Scrum e Práticas de XP
Para operacionalizar o modelo Iterativo e Incremental no contexto de desenvolvimento assistido por IA, o grupo combina a estrutura de gestão do **Scrum** com práticas técnicas do **eXtreme Programming (XP)**:

* **Scrum (Gestão do Processo):** O trabalho organiza-se em torno de um *Product Backlog* priorizado por valor (MoSCoW), executado nos 2 Sprints definidos para a fase de construção (janeiro), com inspeção e adaptação contínua e uma *Definition of Done* rigorosa para cada incremento.
* **XP (Excelência Técnica com IA):**
  * **Test-Driven Development (TDD):** Os casos de teste são escritos pelo grupo antes de solicitar a implementação à IA, funcionando como barreira de verificação contra alucinações e erros de lógica (nomeadamente na concorrência das reservas de aulas).
  * **Programação em Par Humano-IA:** A IA atua como geradora de código enquanto o elemento do grupo assume o papel de revisor/navegador, garantindo desenho simples (*Simple Design*) e refatoração contínua. 