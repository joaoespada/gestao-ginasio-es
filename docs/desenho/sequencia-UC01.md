# Diagrama de Sequência — UC01: Gerir Membros e Subscrições

Representação das interações para o registo de novos membros com plano associado (`RF01`) e alteração do estado de subscrição (`RF02`), alinhada com `docs/desenho/classes.md`.

```mermaid
sequenceDiagram
    actor Rec as Rececionista
    participant P as Plano
    participant M as Membro

    Note over Rec,M: Fluxo Principal — Registo de Novo Membro (RF01)
    Rec->>P: validarFaixaHoraria()
    P-->>Rec: true (plano valido selecionado)
    Rec->>M: validarDados(nome, nif, telefone, email)
    alt Dados validos e NIF unico [RN01]
        M-->>Rec: true (membro criado com estado Ativo associado a P)
    else Campos em falta ou NIF duplicado [RN01]
        M-->>Rec: false (erro de validacao)
    end

    Note over Rec,M: Fluxo Alternativo 1a — Alterar Estado de Subscricao (RF02)
    alt Suspender subscricao [RN02]
        Rec->>M: suspender()
        M-->>Rec: estadoSubscricao = Suspenso
    else Reativar subscricao
        Rec->>M: ativar()
        M-->>Rec: estadoSubscricao = Ativo
    end
```