Índice Analítico
----------------

* 1. [Descrição do Documento](#1-identificação-do-documento)
* 2. [Procedimentos](#2-procedimentos)

Documento de Procedimentos (Código fonte 3)
--------------------------------------

## 1. Descrição do Documento

| Artefato Avaliado |Descrição do artefato| Nome do Responsável |
|-------------------|---------------------|---------------------|
| Código fonte | Funções adicionais da especificação do aplicativo | Renan Ofugi Mikami e Gustavo Moraes|

## 2. Procedimentos

Os testes foram realizados de forma orientada a casos de uso e executados manualmente. Os casos de teste no DroidMetronome são possíveis entradas de usuário através da interface gráfica do aplicativo:

**Casos de teste CSU3: Definir Compasso**

* [ ] O usuário só pode selecinar os valores do numerador válidos e pré-determinados pelo [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR));

| Caso de teste | Descrição | Entrada | Resultado Esperado |
|---------------|-----------|---------|--------------------|
|       CT1-3   | beat < 1      | 0  | Inválido        |
|       CT2-3   | beat = 1      | 1  |álido          |
|       CT4-3   | 1 < beat < 16 | 8  |álido          |
|       CT6-3   | beat = 16     | 16 |álido          |
|       CT7-3   | beat > 16     | 17 | Inválido        |

**Casos de teste CSU7: Escolher Figura Rítmica**

* [ ] O usuário só pode selecinar os valores do denominador válidos e pré-determinados pelo [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR));

* OBS: O caso de teste obrigatoriamente deverá ser um número válido que atenda a seguinte expressão: 2^x, sendo x >= 1 e <=5 pois as opções são fixas na interface de usuário, e portanto válidas.

| Caso de teste | Descrição | Entrada | Saída Esperada |
|---------------|-----------|---------|----------------|
|       CT1-7     | den < 2      | 1  | Inválido         |
|       CT2-7     | den = 2      | 2  |álido           |
|       CT3-7     | 2 < den < 4 | 3  | Inválido         |
|       CT4-7     |den = 4 | 4  |álido           |
|       CT5-7     | 4 < den < 8 | 6  | Inválido         |
|       CT6-7     | den = 8 | 8  |álido           |
|       CT7-7     | 8 < den < 16 | 10  | Inválido         |
|       CT8-7     | den = 16 | 16  |álido           |
|       CT9-7     | 16 < den < 32 | 20  | Inválido         |
|       CT10-7     | den = 32 | 32 |álido           |
|       CT11-7     | den > 32     | 33 | Inválido         |

**Casos de teste CSU4: Definir Velocidade**

* [ ] O sistema inicializa com o valor padrão de 120 BPMs;
* [ ] O sistema executa as batidas sem oscilação dessas para uma determinada velocidade nas diferentes velocidas possíveis de BPMs;
* [ ] É possível definir a velocidade do metrônomo dentro do intervalo de 10 a 300 bpms;

| Caso de teste | Descrição  | Entrada | Resultado Esperado |
|---------------|----------------|-----|----------------|
|       CT1-4     | BPM < 10       | 9   | Inválido       |
|       CT2-4     | BPM = 10       | 10  |álido         |
|       CT3-4     | 10 < BPM < 300 | 100  |álido        |
|       CT5-4     | BPM = 300      | 300 |álido         |
|       CT6-4     | BPM > 300      | 301 | Inválido       |

**Casos de teste CSU5: Definir Som**

* [ ] O Som padrão é bit8;
* [ ] Interface possibilita a troca dos sons;

| Caso de teste | Nome  |  Resultado Esperado  |
|---------------|-------|----------------------|
|       CT1-5     | bit8      | Tocar bit8       |
|       CT2-5     | hithats   | Tocar hithats    |
|       CT3-5     | kick clap | Tocar kick clap  |
|       CT5-5     | beep      | Tocar beep       |

**Casos de teste CSU6: Definir Timer**

* [ ] O tempo padrão é 1 min;
* [ ] Há opção de não escolher timer(tempo infinito);
* [ ] Interface permite a troca do timer;

| Caso de teste | Descrição  | Entrada | Resultado Esperado |
|---------------|----------------|-----|-----------------|
|       CT1-6     | timer < 1       | 0   | Inválido       |
|       CT2-6     | timer = 1       | 1  |álido          |
|       CT3-6     | 1 < timer < 15 | 10  |álido          |
|       CT5-6     | timer = 15      | 15 |álido          |
|       CT6-6     | timer > 15      | 30 | Inválido        |

**Casos de teste CSU8: Abrir Configurações**
* [ ] Interface permite abrir e fechar as configurações;
* [ ] Abrir e fechar as configurações não interrompe a execução sonora do metrônomo;
* [ ] Nas configurações é possível acessar os casos de uso CSU9, CSU10 e CSU11;

**Casos de teste CSU9: Visualizar Informações**
* [ ] É possivel ler informações sobre o aplicativo;
* [ ] Abrir e fechar as informações não interrompe a execução sonora do metrônomo;

**Casos de teste CSU10: Definir Modo Vibratório**
* [ ] É possível habilitar e desabilitar o modo vibratório;
* [ ] A vibração é sincronizada com as batidas do metronomo;
* [ ] A aplicativo obrigatoriamente inicializa com o modo vibratório desativado;
* [ ] O delay deverá ser quase imperceptível ao usuário em relação a emissão sonora;

**Casos de teste CSU11: Definir Modo LED**
* [ ] É possível habilitar e desabilitar o modo LED;
* [ ] A luz pisca de forma sincronizada com as batidas do metronomo;
* [ ] A aplicativo obrigatoriamente inicializa com o modo LED desativado;
* [ ] O delay deverá ser quase imperceptível ao usuário em relação a emissão sonora;
* [ ] A função de emissão de luz deve ser realizada em uma thread diferente da thread utilizada para emitir os sinais sonoros.

**Casos de teste CSU2: Reproduzir Compasso (testes de integração)**

Os testes realizados para o CSU2 é equivalente aos **testes de integração** realizados, pois seu resultado é dependente das configurações dos outros casos de uso.

* [ ] O sistema executa as batidas com baixa latência com todos os sons disponíveis;

| Caso de teste | `10 <= BPM <= 300` | `1 < beat <= 16` | `(2 <= den <= 32) && (den = 2^x)` | Resultado Esperado
|---------------|:------------------:|:-----------------:|:---------------------------------:|-------------------|
|      CT1-2    | 100 | 5  | 8 | Válido   |
|      CT2-2    | 100 | 5  | 3 | Inválido |
|      CT3-2    | 100 | 20 | 8 | Inválido |
|      CT4-2    | 100 | 20 | 3 | Inválido |
|      CT5-2    | 1   | 5  | 8 | Inválido |
|      CT6-2    | 1   | 5  | 3 | Inválido |
|      CT7-2    | 1   | 20 | 8 | Inválido |
|      CT8-2    | 1   | 20 | 3 | Inválido |

**Casos de teste CSU1: Executar Metrônomo (testes de sistema)**

###Procedimentos referentes à qualidade das funções do app
Estes procedimentos asseguram que o app entrega a funcionalidade esperada ao usuário

**Procedimentos de design padrão**

* [ ] O app não redefine uma função esperada de um ícone de sistema
* [ ] Se o app oferece uma versão customizada da padrão do sistema, este ícone lembra fortemente o ícone de sistema que executa a mesma funcionalidade
* [ ] O app não redefine os padrões de interface gráfica do android, como ícones ou comportamentos que possam confundir ou atrapalhar os usuários.

**Procedimentos de navegação**

* [ ] O app suporta o design padrão do Android, e não faz nenhuma modificação nas teclas de navegação do sistema operacional
* [ ] Pressionando o botão home em qualquer tela do app, irá levar o usuário à tela principal do Android

**Procedimentos de áudio**

* [ ] Áudio não toca quando a tela está desligada, a menos que seja uma característica fundamental
* [ ] Áudio não toca quando a tela está bloqueada, a menos que seja uma característica fundamental
* [ ] Áudio não toca quando está na tela principal do Android, ou por cima de outro app, a menos que seja uma característica fundamental
* [ ] Caso o app seja parado por outra função mais importante do celular, ele retorna a executar quando o app for prioridade novamente, ou então indica pro usuário que o som foi pausado.

**Procedimentos de estabilidade**

* [ ] O app não para de funcionar, força o fechamento, congela ou alguma outra função anormal em qualquer aparelho que tenha os requisitos para rodar

**Procedimentos de performance**

* [ ] O app carrega rápido ou da um feedback para o usuário na tela se o app demorar mais de 2 segundos para carregar 

**Procedimentos de mídia**

* [ ] A reprodução de som ou vídeo é fluída, sem travamentos ou delays

