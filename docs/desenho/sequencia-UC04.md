# Diagrama de Sequência — UC04: Gerir Sessões de Aulas de Grupo

Representação das interações para o agendamento de sessões de aulas de grupo no mapa semanal (`RF09`), alinhada com `docs/desenho/classes.md`.

```mermaid
sequenceDiagram
    actor PT as Personal Trainer
    participant SA as SessaoAula

    Note over PT,SA: Fluxo Principal — Agendar Sessao de Aula de Grupo (RF09)
    PT->>SA: validarDados()
    alt Campos obrigatorios preenchidos e lotacaoMaxima > 0
        SA-->>PT: true (sessao publicada no mapa semanal)
    else Dados invalidos ou lotacao nula/negativa
        SA-->>PT: false (erro de validacao)
    end
```
