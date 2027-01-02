# Código-Fonte (`src/`)

Diretório reservado para a implementação da plataforma na etapa **E4**, seguindo a arquitetura definida em `docs/arquitetura.md` e a *stack* aprovada no `docs/adr/ADR-003-stack-tecnologica.md`:

* `src/backend/` — Web API REST em **.NET (ASP.NET Core)** organizada nas camadas de Apresentação (Endpoints), Domínio/Serviços (`Ginasio`, `Plano`, `Membro`, `RegistoAcesso`, `SessaoAula`, `Reserva` e regras `RN01`–`RN08`) e Persistência (`EF Core` + `SQLite`).
* `src/frontend/` — Aplicação cliente SPA em **React** com vistas separadas por perfil de utilizador (Rececionista, Gestor, Personal Trainer e Membro).
