# Diagrama de Sequência — UC02: Configurar Planos e Lotação Global

Representação da configuração de tipologias de planos com limites horários (`RF03`), consulta da ocupação em tempo real (`RF07`) e atualização da capacidade máxima global (`RF08`).

```mermaid
sequenceDiagram
    actor Gestor as Gestor do Ginasio
    participant P as Plano
    participant G as Ginasio

    Note over Gestor,G: Fluxo Principal — Configurar Plano e Consultar Lotacao (RF03, RF07)
    Gestor->>P: validarFaixaHoraria()
    alt Hora de inicio anterior a hora de fim [RN03]
        P-->>Gestor: true (tipologia de plano guardada)
    else Faixa horaria invalida [RN03]
        P-->>Gestor: false (erro de intervalo horario)
    end

    Gestor->>G: obterPercentagemOcupacao()
    G-->>Gestor: lotacaoAtual, capacidadeMaxima, percentagem

    Note over Gestor,G: Fluxo Alternativo 4a — Atualizar Capacidade Global (RF08)
    opt Alterar limite maximo de lotacao [RN04]
        Gestor->>G: atualizarCapacidade(novaCapacidade)
        G-->>Gestor: capacidadeMaxima atualizada
    end
```