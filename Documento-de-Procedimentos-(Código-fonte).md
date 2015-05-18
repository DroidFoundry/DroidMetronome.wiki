Índice Analítico
----------------

* 1. [Descrição do Documento](#1-identificação-do-documento)
* 2. [Procedimentos](#2-procedimentos)

Documento de Procedimentos (Código fonte)
--------------------------------------

## 1. Descrição do Documento

| Artefato Avaliado |Descrição do artefato| Nome do Responsável |
|-------------------|---------------------|---------------------|
| Código fonte | Funções básicas do especificação do aplicativo | Gustavo Moraes e Pedro Henrique |

## 2. Procedimentos

Os casos de teste no DroidMetronome são possíveis entradas de usuário através da interface gráfica do aplicativo:

**Casos de teste para andamento musical (função `Compasso.setFrequencia`)**

| Caso de teste | Descrição | Entrada | Saída Esperada |
|---------------|-----------|---------|----------------|
|       CT1     | BPM < 10  |    9    | Inválido       |
|       CT2     | BPM = 10  |    10   | Válido         |
| CT3     | 10 < BPM < 300  |    120  | Válido         |
|       CT4     | BPM = 300 |    300  | Válido         |
|       CT5     | BPM > 300 |    301  | Inválido       |

**Casos de teste para "numerador" do compasso (função `Compasso.setQuantidadeBatidas`)**

| Caso de teste | Descrição | Entrada | Saída Esperada |
|---------------|-----------|---------|----------------|
|       CT1     | beat < 1  |    -5   | Inválido       |
|       CT2     | beat = 0  |    0    | Inválido       |
|       CT3     | beat = 1  |    1    | Válido         |
|       CT4     | 1 < beat < 16 |  4  | Válido         |
|       CT5     | beat = 16 |    16   | Válido         |
|       CT6     | beat > 16 |    17   | Inválido       |
