# ADR-002: Persistência Relacional com Transações ACID para Controlo de Concorrência

* **Estado:** Aceite
* **Data:** 2026-12-29
* **Decisores:** João Espada, Diogo Mata, André Oliveira

---

## Contexto

Vários requisitos funcionais e não funcionais do sistema exigem integridade referencial estrita e controlo de concorrência (`RNF02`):
* Impedir que dois pedidos simultâneos de check-in ultrapassem a `capacidadeMaxima` global do `Ginasio` (`RF08`, `RN04`).
* Garantir que, quando uma `SessaoAula` atinge a lotação máxima, os pedidos concorrentes seguintes sejam inseridos na lista de espera pela ordem exata de chegada (FIFO, `RF11`, `RN07`) e que o cancelamento promova corretamente o primeiro da fila (`RF12`, `RN08`).
* Assegurar a unicidade do NIF de cada `Membro` (`RN01`) e a prevenção de reservas duplicadas na mesma sessão (`RN06`).

## Opções Consideradas

1. **Armazenamento em Memória ou Ficheiros JSON:** Guardar coleções de objetos em memória ou serializados em ficheiros locais.
   * *Prós:* Configuração imediata sem motor de base de dados.
   * *Contras:* Perda de dados ao reiniciar o servidor (com exceção de escrita síncrona em ficheiro), ausência de índices únicos nativos e risco elevado de corrupção ou *race conditions* em pedidos simultâneos.
2. **Base de Dados Orientada a Documentos (NoSQL, ex.: MongoDB):** Persistir documentos JSON sem esquema rígido.
   * *Prós:* Flexibilidade de estrutura e mapeamento direto para JSON.
   * *Contras:* As relações entre `Membro`, `Plano`, `RegistoAcesso`, `SessaoAula` e `Reserva` são fortemente estruturadas e relacionais; exigiriam lógica adicional para garantir restrições de unicidade composta e transações multi-entidade.
3. **Base de Dados Relacional com Transações ACID (SQLite em desenvolvimento/testes e PostgreSQL/SQL Server em produção):** Utilizar tabelas normalizadas, chaves únicas, chaves estrangeiras e transações com isolamento adequado.
   * *Prós:* Garante atomicidade e isolamento nas operações críticas (verificar vagas + criar `Reserva` ou incrementar `lotacaoAtual`); impõe unicidade de `nif` e `(membro_id, sessao_id)` diretamente na base de dados; integra-se nativamente com o ORM do backend.
   * *Contras:* Requer definição prévia do esquema relacional e gestão de migrações sempre que o modelo de dados evoluir.

## Decisão

Optou-se pela **Opção 3 — Base de Dados Relacional com Transações ACID**, utilizando SQLite para execução local leve e testes automatizados rápidos, mantendo compatibilidade total com PostgreSQL/SQL Server através do ORM do backend.

## Consequências

* **Positivas:**
  * Cumprimento nativo do `RNF02` (consistência transacional nas reservas e lotação) e das regras `RN01`, `RN04`, `RN06`, `RN07` e `RN08`.
  * Consultas eficientes por intervalo de datas para o histórico de 90 dias (`RN05`) e ordenação determinística da fila FIFO (`posicaoFila` / timestamp).
  * Execução simples em qualquer máquina do grupo sem necessidade de instalar servidores pesados durante o desenvolvimento.
* **Negativas / Compromissos:**
  * Implica criar e versionar migrações da base de dados sempre que forem alterados atributos ou relações das entidades.
  * Obriga a envolver as operações de check-in, reserva e cancelamento com promoção em blocos transacionais explícitos na camada de serviço.