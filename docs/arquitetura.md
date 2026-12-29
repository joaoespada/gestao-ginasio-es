# Arquitetura do Sistema — Plataforma de Gestão de Ginásio

## 1. Visão Geral e Estilo Arquitetural

O sistema adota uma **Arquitetura Cliente-Servidor Desacoplada com Backend em Camadas (Monólito Modular)**, composta por uma *Single Page Application* (SPA) em **React** no cliente e uma **Web API REST em .NET** no servidor, apoiada por uma base de dados relacional transacional.

Esta organização separa claramente a interface de utilizador da lógica de negócio e da persistência, garantindo que as entidades e operações definidas no desenho detalhado (`docs/desenho/classes.md`) permanecem isoladas de detalhes de apresentação ou de transporte HTTP.

---

## 2. Diagrama de Componentes e Fronteiras

```mermaid
flowchart TB
    subgraph Cliente["Cliente (Browser)"]
        UI["Frontend SPA (React)<br/>Perfis: Rececionista, Gestor, Personal Trainer, Membro"]
    end

    subgraph Servidor["Servidor Aplicacional (.NET Web API)"]
        API["Camada de Apresentação / API REST<br/>Endpoints, Validação de Entrada e Autenticação/Perfis"]
        DOM["Camada de Domínio e Serviços<br/>Entidades: Ginasio, Plano, Membro, RegistoAcesso, SessaoAula, Reserva<br/>Regras de Negócio: RN01 a RN08"]
        PERS["Camada de Acesso a Dados (Repositórios / ORM)<br/>Gestão de Transações ACID e Concorrência"]
    end

    subgraph Dados["Persistência"]
        BD[("Base de Dados Relacional<br/>Tabelas de Membros, Planos, Acessos, Sessões e Reservas")]
    end

    UI <-->|"HTTPS / JSON (REST API)"| API
    API --> DOM
    DOM --> PERS
    PERS <-->|"SQL / Transações"| BD
```

---

## 3. Responsabilidades por Camada

1. **Frontend SPA (`React`):**
   * Renderiza os ecrãs específicos por perfil de utilizador (registo de membros, controlo de check-in/check-out, consulta de lotação em tempo real, mapa semanal de aulas e gestão de reservas).
   * Comunica exclusivamente com o backend através de pedidos REST/JSON, sem replicar regras críticas de negócio no lado do cliente.
2. **Camada de Apresentação / API REST (`.NET`):**
   * Expõe os recursos associados aos casos de utilização `UC01` a `UC05`.
   * Valida o formato dos dados recebidos e aplica o controlo de acesso por perfil (`RNF04`).
3. **Camada de Domínio e Serviços (`.NET`):**
   * Implementa o modelo de domínio desenhado em `docs/desenho/classes.md` e executa as regras de negócio `RN01`–`RN08` (unicidade de NIF, bloqueio por estado `Suspenso`, validação da faixa horária do plano, limite global de lotação, janela de 48h, fila de espera FIFO e promoção automática até 2h antes da aula).
4. **Camada de Acesso a Dados e Base de Dados Relacional:**
   * Garante a persistência durável e o controlo transacional nas operações concorrentes de check-in e reserva de vagas (`RNF02`).

---

## 4. Justificação Face aos Requisitos Não Funcionais (`RNF`)

| Requisito | Como a Arquitetura Responde |
| :--- | :--- |
| **RNF01 — Desempenho** (`< 2s` no p95 com 50 utilizadores) | A API `.NET` processa pedidos leves em JSON sobre ligações persistentes, enquanto o frontend `React` carrega apenas os dados necessários por vista (como o histórico filtrado aos últimos 90 dias definido na `RN05`). |
| **RNF02 — Consistência e Concorrência** | O backend centraliza toda a escrita numa única aplicação modular ligada a uma base de dados relacional com transações ACID, impedindo condições de corrida (*race conditions*) na atribuição da última vaga de uma `SessaoAula` (`RN07`) ou no incremento da `lotacaoAtual` do `Ginasio` (`RN04`). |
| **RNF03 — Disponibilidade** (`99,5%` mensal) | A arquitetura *stateless* da API REST facilita o reinício rápido de instâncias sem perda de sessão de negócio e simplifica rotinas automáticas de cópia de segurança da base de dados. |
| **RNF04 — Segurança e Privacidade (RGPD)** | O controlo de autorização é aplicado centralmente nos endpoints da API `.NET` antes de aceder ao domínio, assegurando que cada perfil executa apenas os seus casos de uso e que todos os dados pessoais utilizados em desenvolvimento e testes são fictícios. |