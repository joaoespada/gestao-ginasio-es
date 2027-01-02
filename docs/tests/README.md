# Testes Automatizados (`tests/`)

Diretório reservado para os projetos de testes automatizados da etapa **E4**, alinhados com os casos de teste, partições de equivalência e valores-limite especificados em `docs/plano_testes.md`:

* `tests/unit/` — Testes unitários em **xUnit** às regras de negócio (`RN01`–`RN08`) e transições de estado da entidade `Reserva`.
* `tests/integration/` — Testes de integração sobre os endpoints da API `.NET` e transações concorrentes em base de dados `SQLite` (`CT01` a `CT11`).