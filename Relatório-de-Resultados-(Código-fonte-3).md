<!--- O título da página deve ser no seguinte formato:

Relatório de Resultados ([nome do artefato])
-->

Índice Analítico
----------------

* 1. [Stakeholders destinados](#1-stakeholders-destinados)
* 2. [Resultados Detalhados de Artefatos](#2-resultados-detalhados-de-artefatos)
* 3. [Comentários adicionais](#3-comentários-adicionais)

Relatório de Resultados (Código fonte 3)
----------------

##1. Stakeholders destinados

| Nome | Função |
|------|--------|
| Paulo de Oliveira | Desenvolvedor e Gerente de Qualidade |
| Pedro Henrique | Desenvolvedor e Mantenedor |

##2. Resultados Detalhados de Artefatos

Os testes foram realizados de forma orientada a casos de uso e executados manualmente. Os casos de teste no DroidMetronome são possíveis entradas de usuário através da interface gráfica do aplicativo:

### Casos de teste CSU3: Definir Compasso

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| O usuário só pode selecinar os valores do denominador válidos e pré-determinados pelo [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR)) | Aprovado | ---

| Caso de teste | Entrada | Saída esperada | Resultado | Comentário |
|---------------|---------|----------------|-----------|------------|
|       CT1-3   | 0  | Inválido        | Inválido | Não é possível selecionar esse valor na interface gráfica.
|       CT2-3   | 1  | Válido          | Válido | ---
|       CT4-3   | 8  | Válido          | Válido | ---
|       CT6-3   | 16 | Válido          | Válido | ---
|       CT7-3   | 17 | Inválido        | Inválido | Não é possível selecionar esse valor na interface gráfica.

### Casos de teste CSU7: Escolher Figura Rítmica

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| O usuário só pode selecionar os valores do denominador válidos e pré-determinados pelo [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR)) | Aprovado | ---

| Caso de teste | Entrada | Saída esperada | Resultado | Comentário |
|---------------|---------|----------------|-----------|------------|
|     CT1-7     | 1  | Inválido | ***Válido***   | "1" equivaleria à figura rítmica 4 (compasso **4/4** por ex.)
|     CT2-7     | 2  | Válido   | Válido         | "2" equivaleria à figura rítmica 8 (compasso **3/8** por ex.)
|     CT3-7     | 3  | Inválido | ***Válido***   | "3" equivaleria à figura rítmica 12 (compasso **4/12** por ex., o que **não existe** em Música).
|     CT4-7     | 4  | Válido   | Válido         | "4" equivaleria à figura rítmica 16 (compasso **12/16** por ex.)
|     CT5-7     | 6  | Inválido | ***Válido***   | "6" equivaleria à figura rítmica 24 (compasso **8/24** por ex., o que **não existe** em Música).
|     CT6-7     | 8  | Válido   | ***Inválido*** | Não é possível selecionar esse valor na interface gráfica.
|     CT7-7     | 10 | Inválido | Inválido | Não é possível selecionar esse valor na interface gráfica.
|     CT8-7     | 16 | Válido   | ***Inválido*** | Não é possível selecionar esse valor na interface gráfica.
|     CT9-7     | 20 | Inválido | Inválido | Não é possível selecionar esse valor na interface gráfica.
|    CT10-7     | 32 | Válido   | ***Inválido*** | Não é possível selecionar esse valor na interface gráfica.
|    CT11-7     | 33 | Inválido | Inválido | Não é possível selecionar esse valor na interface gráfica.

### Casos de teste CSU4: Definir Velocidade

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| O sistema inicializa com o valor padrão de 120 BPMs; | Aprovado | ---
| O sistema executa as batidas sem oscilação dessas para uma determinada velocidade nas diferentes velocidas possíveis de BPMs; | Aprovado | ---
| É possível definir a velocidade do metrônomo dentro do intervalo de 10 a 300 bpms; | Aprovado | ---

| Caso de teste | Descrição  | Entrada | Resultado Esperado | Resultado | Comentário |
|---------------|----------------|-----|--------------------|-----------|------------|
|       CT1-4     | BPM < 10       | 9   | Inválido       | Inválido | --
|       CT2-4     | BPM = 10       | 10  | Válido         | Válido | --
|       CT3-4     | 10 < BPM < 300 | 100  | Válido        | Válido | --
|       CT5-4     | BPM = 300      | 300 | Válido         | Válido | --
|       CT6-4     | BPM > 300      | 301 | Inválido       | Inválido | --

### Casos de teste CSU5: Definir Som

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| O Som padrão é bit8; | Aprovado | ---
| Interface possibilita a troca dos sons; | Aprovado | ---

| Caso de teste | Nome  |  Resultado Esperado  | Resultado | Comentário |
|---------------|-------|----------------------|-----------|------------|
|       CT1-5     | bit8      | Tocar bit8     | Aprovado | -- 
|       CT2-5     | hithats   | Tocar hithats  | Aprovado |-- 
|       CT3-5     | kick clap | Tocar kick clap | Aprovado | --
|       CT5-5     | beep      | Tocar beep     | Aprovado | --

### Casos de teste CSU6: Definir Timer

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| O tempo padrão é 1 min; | Aprovado | ---
| Há opção de não escolher timer(tempo infinito); | Aprovado | ---
| Interface permite a troca do timer; | Aprovado | ---

| Caso de teste | Descrição  | Entrada | Resultado Esperado | Resultado | Comentário |
|---------------|----------------|-----|-------------------|------------|------------|
|       CT1-6     | timer < 1       | 0   | Inválido       | Inválido | --
|       CT2-6     | timer = 1       | 1  | Válido          | Inválido | Apesar da entrada ser aceita, o timer não dura o tempo estimulado pela entrada 
|       CT3-6     | 1 < timer < 15 | 10  | Válido          | Inválido | Apesar da entrada ser aceita, o timer não dura o tempo estimulado pela entrada 
|       CT5-6     | timer = 15      | 15 | Válido          | Inválido | Apesar da entrada ser aceita, o timer não dura o tempo estimulado pela entrada 
|       CT6-6     | timer > 15      | 30 | Inválido        | Inválido | --

### Casos de teste CSU8: Abrir Configurações

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| Interface permite abrir e fechar as configurações; | Aprovado | ---
| Abrir e fechar as configurações não interrompe a execução sonora do metrônomo; | Aprovado | ---
| Nas configurações é possível acessar os casos de uso CSU9, CSU10 e CSU11; | Aprovado | ---

### Casos de teste CSU9: Visualizar Informações

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| É possível ler informações sobre o aplicativo; | Aprovado | ---
| Abrir e fechar as informações não interrompe a execução sonora do metrônomo; | Aprovado | ---

### Casos de teste CSU10: Definir Modo Vibratório

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| É possível habilitar e desabilitar o modo vibratório; | Aprovado | ---
| A vibração é sincronizada com as batidas do metronomo; | Aprovado | ---
| A aplicativo obrigatoriamente inicializa com o modo vibratório desativado; | Aprovado | ---

### Casos de teste CSU11: Definir Modo LED

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| É possível habilitar e desabilitar o modo LED; | Aprovado | ---
| A luz pisca de forma sincronizada com as batidas do metrônomo; | Reprovado | A luz pisca quando o modo LED é ativado, porém apresenta um atraso significativo no tempo das batidas quando o LED é ligado
| O aplicativo obrigatoriamente inicializa com o modo LED desativado; | Aprovado | ---
| A função de emissão de luz deve ser realizada em uma thread diferente da thread utilizada para emitir os sinais sonoros | Reprovado | As ações são realizadas na mesma thread


### Casos de teste CSU2: Reproduzir Compasso (testes de integração)

| Caso de teste | Entradas: `10 <= BPM <= 300` | `1 < beat <= 16` | `(2 <= den <= 32) && (den = 2^x)` | Saída esperada | Resultado | Comentário |
|---------------|---------|----------------|-----------|------------|----------|-----------|
|      CT1-2    | 100 | 5  | 8 | Válido   | Válido   | ---   |
|      CT2-2    | 100 | 5  | 3 | Inválido | Inválido | O valor de `den` é inválido (apenas *exponencial de 2*) |
|      CT3-2    | 100 | 20 | 8 | Inválido | Inválido | O valor de `beat` é inválido (o máximo é **16**) |
|      CT4-2    | 100 | 20 | 3 | Inválido | Inválido | O valor de `beat` e `den` são inválidos |
|      CT5-2    | 1   | 5  | 8 | Inválido | Inválido | O valor de `BPM` é inválido (mínimo 10 BPM) |
|      CT6-2    | 1   | 5  | 3 | Inválido | Inválido | O valor de `BPM` e `den` são inválidos |
|      CT7-2    | 1   | 20 | 8 | Inválido | Inválido | O valor de `BPM` e `beat` são inválidos |
|      CT8-2    | 1   | 20 | 3 | Inválido | Inválido | Todos os valores são inválidos |

### Procedimentos de testes de sistema (CSU1: Executar Metrônomo)

Estes procedimentos asseguram que o app entrega as funcionalidades esperadas ao usuário.

| Procedimentos de design padrão e navegação | Resultado | Comentário |
|-------------|-----------|------------|
| O app implementa os guidelines de design da Google (*Material Design*) | Aprovado | Algumas partes da interface foram elaboradas sem usar a [biblioteca de suporte de design da Google](http://android-developers.blogspot.com/2015/05/android-design-support-library.html)
| O app não redefine uma função (*affordance*) esperada de um ícone de sistema | Aprovado | --- |
| Se o app oferece uma versão customizada da padrão do sistema, este ícone lembra fortemente o ícone de sistema que executa a mesma funcionalidade | Aprovado | O ***DroidMetronome*** não é um aplicativo que poderá vir a ser pré-instalado em sistema Android. |
| O app não redefine os padrões de interface gráfica do android, como ícones ou comportamentos que possam confundir ou atrapalhar os usuários. | Aprovado | --- |
| O app suporta o design padrão do Android, e não faz nenhuma modificação nas teclas de navegação do sistema operacional | Aprovado | --- |
| Pressionando o botão home em qualquer tela do app, irá levar o usuário à tela principal do Android | Aprovado | Caso o metrônomo esteja tocando e o usuário aperte o botão *home*, o metrônomo continuará tocando em *background*.

| Procedimentos de áudio | Resultado | Comentário |
|-------------|-----------|------------|
| Caso um outro app execute áudio junto com o metrônomo, este deve continuar a tocar sem interromper e sem ser interrompido ou mudar o volume | Aprovado | Ambos os aplicativos tocam o som concorrentemente sem alterações. |

| Procedimentos de estabilidade | Resultado | Comentário |
|-------------|-----------|------------|
| O app não para de funcionar, força o fechamento, congela ou alguma outra função anormal em qualquer aparelho que tenha os requisitos para rodá-lo. | Aprovado | Qualquer aparelho com Android 4.0+ e CPU dual-core de 1GHz+ e memória RAM de 512MB+ pode executar satisfatoriamente o ***DroidMetronome***. |

| Procedimentos de performance | Resultado | Comentário |
|-------------|-----------|------------|
| O app carrega rápido ou dá um feedback para o usuário na tela se o app demorar mais de 2 segundos para carregar | Aprovado | Não existe retorno de *feedback* por parte do app para avisar o usuário do carregamento de algo no mesmo. No entanto, não há necessidade disso, pois o app não demora para carregar. |
| O app executa as batidas com baixa latência (imperceptível para ouvidos humanos) para todos os sons disponíveis. | Aprovado | --- |

## 3. Comentários adicionais

* Em relação aos [casos de teste do CSU7](#casos-de-teste-csu7-escolher-figura-rítmica), nota-se que os valores disponíveis na interface gráfica são **1, 2, 3, 4, 5, 6** e **7**. Fazendo a conversão desse número para um número de figura rítmica real, observou-se que os valores **não estão** obedecendo a regra definida no [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR)) de serem números inteiros que são *exponencial de 2* (`2^x`, sendo `x >= 1` e `x <= 5`). Ao invés disso estão sendo números *múltiplos de 4* (`2*x`, sendo `x >= 1` e `x < 8`).