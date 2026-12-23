# Diagrama de Sequência — UC05: Reservar e Gerir Aulas de Grupo

Representação das interações para reserva de vagas dentro da janela de 48 horas (`RF10`), inscrição em lista de espera FIFO (`RF11`) e cancelamento com promoção automática até 2 horas antes (`RF12`), alinhada com `docs/desenho/classes.md`.

```mermaid
sequenceDiagram
    actor Cliente as Membro
    participant M as Membro
    participant SA as SessaoAula
    participant R as Reserva

    Note over Cliente,R: Fluxo Principal — Reservar Aula ou Entrar em Lista de Espera (RF10, RF11)
    Cliente->>M: podeReservarAulas()
    M-->>Cliente: true (subscricao Ativa com acesso a aulas)

    Cliente->>SA: dentroJanela48h(agora)
    alt Antecedencia superior a 48h ou inscricao duplicada [RN06]
        SA-->>Cliente: false (reserva recusada)
    else Dentro da janela de 48h e elegivel [RN06]
        SA-->>Cliente: true
        Cliente->>SA: estaLotada()
        alt Existem vagas disponiveis
            SA-->>Cliente: false
            Cliente->>R: confirmar()
            R-->>Cliente: estado = Confirmada
        else Aula esgotada (lotacao maxima atingida) [RN07]
            SA-->>Cliente: true
            Cliente->>R: colocarEmEspera(posicao)
            R-->>Cliente: estado = EmEspera (posicao na fila FIFO)
        end
    end

    Note over Cliente,R: Fluxo Alternativo 1a — Cancelamento e Promocao Automatica (RF12)
    Cliente->>SA: permiteCancelamento2h(agora)
    alt Faltam pelo menos 2 horas para o inicio [RN08]
        SA-->>Cliente: true
        Cliente->>R: cancelar()
        R-->>Cliente: estado = Cancelada
        opt Existe membro na lista de espera FIFO [RN08]
            SA->>R: promover()
            SA->>R: avancarPosicaoFila()
        end
    else Faltam menos de 2 horas para o inicio [RN08]
        SA-->>Cliente: false (cancelamento bloqueado)
    end
```
# Diagrama de Sequência — UC05: Reservar e Gerir Aulas de Grupo

Representação das interações para reserva de vagas dentro da janela de 48 horas (`RF10`), inscrição em lista de espera FIFO (`RF11`) e cancelamento com promoção automática até 2 horas antes (`RF12`), alinhada com `docs/desenho/classes.md`.

```mermaid
sequenceDiagram
    actor Cliente as Membro
    participant M as Membro
    participant SA as SessaoAula
    participant R as Reserva

    Note over Cliente,R: Fluxo Principal — Reservar Aula ou Entrar em Lista de Espera (RF10, RF11)
    Cliente->>M: podeReservarAulas()
    M-->>Cliente: true (subscricao Ativa com acesso a aulas)

    Cliente->>SA: dentroJanela48h(agora)
    alt Antecedencia superior a 48h ou inscricao duplicada [RN06]
        SA-->>Cliente: false (reserva recusada)
    else Dentro da janela de 48h e elegivel [RN06]
        SA-->>Cliente: true
        Cliente->>SA: estaLotada()
        alt Existem vagas disponiveis
            SA-->>Cliente: false
            Cliente->>R: confirmar()
            R-->>Cliente: estado = Confirmada
        else Aula esgotada (lotacao maxima atingida) [RN07]
            SA-->>Cliente: true
            Cliente->>R: colocarEmEspera(posicao)
            R-->>Cliente: estado = EmEspera (posicao na fila FIFO)
        end
    end

    Note over Cliente,R: Fluxo Alternativo 1a — Cancelamento e Promocao Automatica (RF12)
    Cliente->>SA: permiteCancelamento2h(agora)
    alt Faltam pelo menos 2 horas para o inicio [RN08]
        SA-->>Cliente: true
        Cliente->>R: cancelar()
        R-->>Cliente: estado = Cancelada
        opt Existe membro na lista de espera FIFO [RN08]
            SA->>R: promover()
            SA->>R: avancarPosicaoFila()
        end
    else Faltam menos de 2 horas para o inicio [RN08]
        SA-->>Cliente: false (cancelamento bloqueado)
    end
```
