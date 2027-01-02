# Definition of Done (DoD) — Projeto de Gestão de Ginásio

Uma tarefa, história de utilizador ou artefacto só é considerado **Concluído (Done)** quando cumprir cumulativamente todos os critérios abaixo:

## 1. Critérios Gerais (Documentação e Controlo de Versões)
* [ ] Todo o trabalho foi desenvolvido numa *branch* dedicada (sem *commits* diretos na `main`) e integrado via **Pull Request** revisto por pelo menos um colega do grupo.
* [ ] Os *commits* foram efetuados a partir da conta Git individual do respetivo autor.
* [ ] A documentação em Markdown (`docs/`) encontra-se atualizada, sem erros de sintaxe e com todos os diagramas Mermaid a renderizar corretamente no GitHub.
* [ ] A matriz de rastreabilidade (`docs/rastreabilidade.md`) reflete a ligação atualizada entre requisitos, desenho, código e casos de teste.

## 2. Critérios de Código e Qualidade (A partir da E4)
* [ ] O código implementado respeita a arquitetura em camadas (`docs/arquitetura.md`) e os nomes das entidades/operações definidas em `docs/desenho/classes.md`.
* [ ] Todos os critérios de aceitação da história e as regras de negócio aplicáveis (`RN01`–`RN08`) estão implementados e validados no backend (`.NET`).
* [ ] Os testes automatizados (`xUnit` no backend e testes de interface/integração) passam a 100%, cobrindo partições de equivalência e valores-limite definidos em `docs/plano_testes.md`.
* [ ] A aplicação compila e arranca sem erros (`dotnet run` no backend e `npm run dev` no frontend React) utilizando apenas dados fictícios (`RNF04`).