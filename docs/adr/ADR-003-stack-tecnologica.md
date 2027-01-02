# ADR-003: Escolha da Stack Tecnológica — React (Frontend) e .NET (Backend)

* **Estado:** Aceite
* **Data:** 2026-12-29
* **Decisores:** João Espada, Diogo Mata, André Oliveira

---

## Contexto

Com a arquitetura cliente-servidor em camadas definida (`ADR-001`) e a necessidade de persistência relacional transacional (`ADR-002`), a equipa precisa de escolher a *stack* tecnológica para implementar o sistema na etapa **E4**. A decisão tem de equilibrar:
* Rapidez de desenvolvimento da interface de utilizador e produtividade com ferramentas de apoio à codificação assistida por IA.
* Robustez na implementação das regras de negócio (`RN01`–`RN08`), controlo de concorrência (`RNF02`) e facilidade de execução de testes automatizados com valores-limite (`docs/plano_testes.md`).
* Aproveitamento da experiência técnica prévia dentro do grupo para desbloquear problemas de configuração ou integração.

## Opções Consideradas

1. **Angular + .NET (ASP.NET Core Web API):**
   * *Prós:* Ecossistema empresarial coeso; forte tipagem de ponta a ponta (TypeScript + C#); elevada experiência prévia de um dos elementos do grupo com ambos os frameworks.
   * *Contras:* Curva de aprendizagem e estrutura inicial (*boilerplate* de módulos, serviços e RxJS) mais pesadas no frontend para os restantes elementos da equipa num prazo académico curto.
2. **React + Node.js (Express/Fastify):**
   * *Prós:* Linguagem única (JavaScript/TypeScript) no cliente e no servidor; arranque rápido do frontend e excelente geração de código com apoio de IA.
   * *Contras:* Menor familiaridade prévia da equipa na estruturação de transações ACID e testes unitários/integração em Node.js face ao ecossistema .NET.
3. **React (Vite) + .NET (ASP.NET Core Web API + EF Core):**
   * *Prós:* Combina um frontend leve, modular e rápido de iterar (**React**) com um backend fortemente tipado (**C# / .NET**), onde a equipa dispõe de maior experiência técnica para gerir transações (`EF Core` + `SQLite`) e testes automatizados (`xUnit`).
   * *Contras:* Utiliza duas linguagens distintas (JavaScript/TypeScript no frontend e C# no backend), exigindo atenção na sincronização dos modelos JSON entre cliente e servidor.

## Decisão

Após debate entre os elementos do grupo, optou-se pela **Opção 3 — React no frontend e .NET (ASP.NET Core Web API) no backend**, como compromisso equilibrado entre agilidade na construção da interface e solidez na camada de domínio, persistência e testes.

## Consequências

* **Positivas:**
  * Acelera a construção dos ecrãs por perfil em React sem impor a sobrecarga estrutural de um framework frontend mais complexo.
  * Tira partido da experiência da equipa em .NET para implementar com segurança as regras `RN01`–`RN08`, as transações de concorrência (`RNF02`) e a suíte de testes automatizados (`xUnit`).
  * Permite documentação automática dos endpoints da API via OpenAPI/Swagger para facilitar a integração frontend-backend.
* **Negativas / Compromissos:**
  * Obriga a manter contratos REST/JSON explícitos entre o projeto React (`src/frontend`) e a Web API .NET (`src/backend`).
  * Requer que todos os elementos tenham instalados tanto o Node.js (para o cliente React) como o .NET SDK (para o servidor e testes).