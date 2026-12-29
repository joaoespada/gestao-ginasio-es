# ADR-001: Adoção de Arquitetura Cliente-Servidor com Backend em Camadas (Monólito Modular)

* **Estado:** Aceite
* **Data:** 2026-12-29
* **Decisores:** João Espada, Diogo Mata, André Oliveira

---

## Contexto

O sistema de gestão de ginásio abrange cinco casos de utilização interdependentes (`UC01` a `UC05`) que partilham entidades centrais do domínio (`Membro`, `Plano`, `Ginasio`, `RegistoAcesso`, `SessaoAula` e `Reserva`) e regras de negócio transversais (`RN01`–`RN08`). Além disso, o projeto tem um prazo académico curto (implementação na E4) e exige simplicidade de execução local e testes automatizados por todos os elementos do grupo.

## Opções Consideradas

1. **Arquitetura de Microsserviços:** Separar cada domínio (Membros, Acessos, Aulas/Reservas) num serviço independente com base de dados própria.
   * *Prós:* Escalabilidade e implantação independentes por módulo.
   * *Contras:* Elevada complexidade operacional (orquestração, comunicação entre serviços, consistência distribuída entre `Membro`, `Plano` e `Reserva`), totalmente desproporcional à dimensão do sistema e ao prazo do projeto.
2. **Aplicação Monolítica com Páginas Renderizadas no Servidor (MVC tradicional sem SPA):** Acoplar vistas HTML diretamente ao backend.
   * *Prós:* Menos projetos no repositório.
   * *Contras:* Menor fluidez na interação de balcão (check-in/check-out e atualização de lotação) e maior acoplamento entre interface e regras de domínio.
3. **Cliente-Servidor Desacoplado (SPA + API REST em Camadas / Monólito Modular):** Separar o cliente web da API REST, mantendo o backend organizado internamente em camadas bem definidas (API, Domínio/Serviços e Repositórios).
   * *Prós:* Fronteira clara entre interface e domínio; fácil de testar unitariamente e por integração; permite trabalho paralelo entre frontend e backend; mantém todas as transações locais na mesma aplicação.
   * *Contras:* Obriga a definir e manter contratos de API (DTOs/JSON) e configurações de CORS entre frontend e backend.

## Decisão

Optou-se pela **Opção 3 — Cliente-Servidor Desacoplado com Backend em Camadas (Monólito Modular)**. O backend concentra o domínio numa única unidade implantável dividida logicamente por responsabilidades, comunicando via REST/JSON com o cliente web.

## Consequências

* **Positivas:**
  * Preserva o alinhamento direto entre as classes do desenho (`docs/desenho/classes.md`) e a camada de domínio do código.
  * Facilita a criação de testes automatizados isolados às regras de negócio (`RN01`–`RN08`) sem depender da interface gráfica.
  * Evita a sobrecarga de infraestrutura distribuída durante a fase E4.
* **Negativas / Compromissos:**
  * Exige disciplina da equipa para não colocar lógica de negócio nos controladores da API nem nos componentes do frontend.
  * Requer documentação clara dos endpoints REST para sincronizar a integração entre cliente e servidor.