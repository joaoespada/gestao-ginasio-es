# Diagrama de Máquina de Estados — Entidade Principal: Reserva

Representação do ciclo de vida de uma `Reserva` de aula de grupo, desde o pedido inicial (`Confirmada` ou `EmEspera`) até aos estados finais (`Cancelada` ou `Concluida`), aplicando as regras de negócio `RN06`, `RN07` e `RN08`.

```mermaid
stateDiagram-v2
    state "Confirmada" as Confirmada
    state "Em Lista de Espera" as EmEspera
    state "Cancelada" as Cancelada
    state "Concluída" as Concluida

    [*] --> Confirmada: confirmar() [RN06 e vagas disponiveis]
    [*] --> EmEspera: colocarEmEspera(posicao) [RN06, RN07 e aula lotada]

    EmEspera --> EmEspera: avancarPosicaoFila() [RN07 e posicao > 1]
    EmEspera --> Confirmada: promover() [RN08 e 1o da fila]
    EmEspera --> Cancelada: cancelar() [desistencia da lista de espera]

    Confirmada --> Cancelada: cancelar() [RN08 e antecedencia >= 2h] / libertar vaga
    Confirmada --> Concluida: [inicio da sessao de aula atingido]

    Cancelada --> [*]
    Concluida --> [*]
```