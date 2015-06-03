Índice Analítico
----------------

* 1. [Descrição do Documento](#1-identificação-do-documento)
* 2. [Procedimentos](#2-procedimentos)

Documento de Procedimentos (Código fonte)
--------------------------------------

## 1. Descrição do Documento

| Artefato Avaliado |Descrição do artefato| Nome do Responsável |
|-------------------|---------------------|---------------------|
| Código fonte | Funções básicas da especificação do aplicativo | Gustavo Moraes e Pedro Henrique |

## 2. Procedimentos

* OBS: Os casos de teste obrigatoriamente não possuem valores inválidos, pelo fato de todos os valores aparecem ao usuário de forma que ele escolha uma das opções exibidas.

Os casos de teste no DroidMetronome são possíveis entradas de usuário através da interface gráfica do aplicativo:

**Casos de teste para andamento musical (função `Compasso.setFrequencia`)**

* [ ] O sistema inicializa com o valor padrão de 120 BPMs;
* [ ] O sistema executa as batidas sem oscilação dessas para uma determinada velocidade nas diferentes velocidas possíveis de BPMs;
* [ ] O sistema executa as batidas sem oscilação dessas com todos os sons disponíveis;
* [ ] É possível definir a velocidade do metrônomo dentro do intervalo de 1 a 300 bpms.;

| Caso de teste | Descrição | Entrada | Saída Esperada |
|---------------|-----------|---------|----------------|
|       CT1     | BPM = 10  |    10   | Válida         |
|       CT2     | 10 < BPM < 300 | 20 | Válido         |
|       CT3     | 10 < BPM < 300 | 150 | Válido         |
|       CT4     | 10 < BPM < 300 | 299 | Válido         |
|       CT5     | BPM = 300  |  300   | Válido         |

**Casos de teste para "numerador" do compasso (função `Compasso.setQuantidadeBatidas`)**

* [ ] O usuário só pode selecinar os valores do numerador válidos e pré-determinados pelo [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR));

| Caso de teste | Descrição | Entrada | Saída Esperada |
|---------------|-----------|---------|----------------|
|       CT1     | beat = 1  |    1    | Válido         |
|       CT2     | 1 < beat < 16 |  2  | Válido         |
|       CT3     | 1 < beat < 16 |  4  | Válido         |
|       CT4     | 1 < beat < 16 |  8  | Válido         |
|       CT5     | beat = 16 |    16   | Válido         |

**Casos de teste para "denominador" do compasso**

* [ ] O usuário só pode selecinar os valores do denominador válidos e pré-determinados pelo [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR));

| Caso de teste | Descrição | Entrada | Saída Esperada |
|---------------|-----------|---------|----------------|
|       CT1     | den = 2  |    2    | Válido         |
|       CT2     | 1 < den < 32 |  4  | Válido         |
|       CT3     | 1 < den < 32 |  16  | Válido         |
|       CT4     | den = 32 |    32   | Válido         |

* OBS: O caso de teste obrigatoriamente atende o requisito de ser um número que tem como resposta a equação : 2^x, sendo x >= 1, pois as opções são fixas na interface de usuário, e portanto válidas.

**Casos de teste de integração**

| Caso de teste | Descrição | Entrada | Saída Esperada |
|---------------|-----------|---------|----------------|
|       CT1     | BPM = 10 && beat = 1 && den = 2  |    10,1,2    | Válido         |
|       CT2     | (10 < BPM < 300) && (1 < beat < 16) && (1 < den < 32) | 20,5,4  | Válido         |
|       CT3     | (10 < BPM < 300) && (1 < beat < 16) && (1 < den < 32) | 150,8,6  | Válido         |
|       CT4     | (10 < BPM < 300) && (1 < beat < 16) && (1 < den < 32) | 290,2,32  | Válido         |
|       CT5     | (10 < BPM < 300) && (1 < beat < 16) && (1 < den < 32) | 11,3,32  | Válido         |
|       CT6     | (10 < BPM < 300) && (1 < beat < 16) && (1 < den < 32) | 13,15,2  | Válido         |
|       CT7     | (10 < BPM < 300) && (1 < beat < 16) && (1 < den < 32) | 12,15,32  | Válido         |
|       CT8     | (10 < BPM < 300) && (1 < beat < 16) && (1 < den < 32) | 299,1,2  | Válido         |
|       CT9     | (10 < BPM < 300) && (1 < beat < 16) && (1 < den < 32) | 290,15,2  | Válido         |
|       CT10    | BPM = 300 && beat = 16 && den = 32 |    300,16,32   | Válido         |