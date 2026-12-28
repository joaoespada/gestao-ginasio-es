# Diagrama de Sequência — UC03: Registar Acessos (Check-in / Check-out)

Representação das interações de validação e registo de entradas (`RF05`, `RF08`), saídas (`RF06`) e consulta de histórico de acessos dos últimos 90 dias (`RF04`), alinhada com `docs/desenho/classes.md`.

```mermaid
sequenceDiagram
    actor Rec as Rececionista
    participant M as Membro
    participant P as Plano
    participant G as Ginasio
    participant RA as RegistoAcesso

    Note over Rec,RA: Fluxo Principal — Registo de Check-in (RF05, RF08)
    Rec->>M: estaAtivo()
    alt Subscricao no estado Suspenso [RN02]
        M-->>Rec: false (acesso recusado: subscricao inativa)
    else Subscricao Ativa [RN02]
        M-->>Rec: true
        Rec->>P: permiteAcessoNaHora(hora)
        alt Hora fora da faixa horaria do plano [RN03]
            P-->>Rec: false (acesso recusado: fora do horario do plano)
        else Hora dentro da faixa horaria [RN03]
            P-->>Rec: true
            Rec->>G: temCapacidadeDisponivel()
            alt Lotacao maxima global atingida [RN04]
                G-->>Rec: false (acesso recusado: lotacao maxima atingida)
            else Capacidade disponivel [RN04]
                G-->>Rec: true
                Rec->>G: incrementarLotacao()
                G-->>Rec: lotacaoAtual incrementada
                Note over Rec,RA: RegistoAcesso criado com dataHoraEntrada
            end
        end
    end

    Note over Rec,RA: Fluxo Principal — Registo de Check-out (RF06)
    Rec->>RA: estaAberto()
    RA-->>Rec: true
    Rec->>RA: registarSaida(hora)
    RA-->>Rec: dataHoraSaida registada
    Rec->>G: decrementarLotacao()
    G-->>Rec: lotacaoAtual decrementada

    Note over Rec,RA: Fluxo Alternativo 1a — Consulta de Historico (RF04)
    opt Consultar acessos dos ultimos 90 dias [RN05]
        Rec->>RA: pertenceUltimos90Dias()
        RA-->>Rec: true (lista cronologica inversa dos registos)
    end
```
