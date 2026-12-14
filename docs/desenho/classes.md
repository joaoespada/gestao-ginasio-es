# Desenho Detalhado — Glossário, Regras de Negócio e Diagrama de Classes

## 1. Glossário de Domínio (Ontologia Leve)

* **Ginásio:** Espaço físico gerido pelo sistema, com uma capacidade máxima global de ocupação simultânea e um contador de lotação atual.
* **Plano:** Tipologia de adesão configurada pelo Gestor, com valor mensal simulado, faixa horária permitida (hora de início e fim) e indicação de acesso a aulas de grupo.
* **Membro:** Cliente registado no sistema com NIF fictício único, associado a um Plano e a um estado de subscrição (`Ativo` ou `Suspenso`).
* **Registo de Acesso:** Evento presencial de entrada (`check-in`) e saída (`check-out`) de um Membro no Ginásio, com registo de data e hora.
* **Sessão de Aula:** Aula de grupo agendada no mapa semanal por um Personal Trainer, com modalidade, data/hora de início, duração, sala e lotação máxima.
* **Reserva:** Pedido de participação de um Membro numa Sessão de Aula, podendo assumir os estados `Confirmada`, `EmEspera` (fila FIFO), `Cancelada` ou `Concluida`.

---

## 2. Catálogo de Regras de Negócio (RN)

| ID | Regra de Negócio | Tipo | Onde se Aplica |
| :--- | :--- | :--- | :--- |
| **RN01** | Cada Membro é identificado por um NIF fictício único e só pode ter uma subscrição associada de cada vez. | Restrição | `UC01` (`RF01`) |
| **RN02** | Um Membro com subscrição no estado `Suspenso` está impedido de efetuar check-in e de reservar aulas de grupo. | Inferência / Restrição | `UC01`, `UC03`, `UC05` (`RF02`, `RF05`, `RF10`) |
| **RN03** | A entrada no ginásio só é válida dentro da faixa horária do Plano subscrito (ex.: plano *Off-Peak* entre as 07h00 e as 17h00). | Restrição | `UC02`, `UC03` (`RF03`, `RF05`) |
| **RN04** | O número de Membros presentes em simultâneo não pode exceder a capacidade máxima global configurada para o Ginásio. | Restrição | `UC02`, `UC03` (`RF07`, `RF08`) |
| **RN05** | O histórico padrão de acessos apresenta os registos dos últimos 90 dias por ordem cronológica inversa. | Cálculo / Filtro | `UC03` (`RF04`) |
| **RN06** | As reservas de aulas de grupo só abrem 48 horas antes do início da sessão e não admitem inscrições duplicadas do mesmo Membro. | Restrição | `UC05` (`RF10`) |
| **RN07** | Quando uma Sessão de Aula atinge a lotação máxima, novos pedidos elegíveis entram numa lista de espera ordenada por chegada (FIFO). | Ação / Restrição | `UC05` (`RF11`) |
| **RN08** | O cancelamento de uma reserva confirmada só é permitido até 2 horas antes do início da aula e promove automaticamente o 1.º da lista de espera. | Restrição / Ação | `UC05` (`RF12`) |

---

## 3. Diagrama de Classes (Mermaid)

```mermaid
classDiagram
    class Ginasio {
        -String nome
        -int capacidadeMaxima
        -int lotacaoAtual
        +temCapacidadeDisponivel() bool
        +incrementarLotacao() void
        +decrementarLotacao() void
        +atualizarCapacidade(int novaCapacidade) void
        +obterPercentagemOcupacao() float
    }

    class Plano {
        -String nome
        -float valorMensal
        -Time horaInicio
        -Time horaFim
        -bool incluiAulas
        +validarFaixaHoraria() bool
        +permiteAcessoNaHora(Time hora) bool
    }

    class Membro {
        -String nome
        -String nif
        -String telefone
        -String email
        -String estadoSubscricao
        +validarDados(String nome, String nif, String telefone, String email) bool
        +ativar() void
        +suspender() void
        +estaAtivo() bool
        +podeReservarAulas() bool
    }

    class RegistoAcesso {
        -DateTime dataHoraEntrada
        -DateTime dataHoraSaida
        +registarSaida(DateTime hora) void
        +estaAberto() bool
        +pertenceUltimos90Dias() bool
    }

    class SessaoAula {
        -String modalidade
        -DateTime dataHoraInicio
        -int duracaoMinutos
        -String sala
        -int lotacaoMaxima
        +validarDados() bool
        +vagasDisponiveis() int
        +estaLotada() bool
        +dentroJanela48h(DateTime agora) bool
        +permiteCancelamento2h(DateTime agora) bool
    }

    class Reserva {
        -DateTime dataHoraPedido
        -String estado
        -int posicaoFila
        +confirmar() void
        +colocarEmEspera(int posicao) void
        +cancelar() void
        +promover() void
        +avancarPosicaoFila() void
    }

    Plano "1" -- "0..*" Membro : define regras de
    Ginasio "1" -- "0..*" RegistoAcesso : controla
    Membro "1" -- "0..*" RegistoAcesso : efetua
    Membro "1" -- "0..*" Reserva : realiza
    SessaoAula "1" -- "0..*" Reserva : recebe
```