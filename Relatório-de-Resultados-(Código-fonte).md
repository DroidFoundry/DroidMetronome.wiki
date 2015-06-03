Índice Analítico
----------------

* 1. [Stakeholders destinados](#1-stakeholders-destinados)
* 2. [Resultados Detalhados de Artefatos](#2-resultados-detalhados-de-artefatos)
* 3. [Comentários adicionais](#3-comentários-adicionais)

Relatório de Resultados (EOR)
----------------

##1. Stakeholders destinados

| Nome | Função |
|------|--------|
| *Paulo de Oliveira Neto* | *Desenvolvedor*|
| *Pedro Henrique Silva Faria* | *Desenvolvedor*|

##2. Resultados Detalhados de Artefatos

**Casos de teste para andamento musical (função `Compasso.setFrequencia`)**

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
|  O sistema inicializa com o valor padrão de 120 BPMs | Aprovado | -- |
|  O sistema executa as batidas sem oscilação dessas para uma determinada velocidade nas diferentes velocidas possíveis de BPMs | Reprovado | A partir de entre 160 e 170 bpms, as batidas começam a ficar irregulares |
| O sistema executa as batidas sem oscilação dessas com todos os sons disponíveis | Reprovado  | A partir de entre 160 e 170 bpms, as batidas começam a ficar irregulares para todos os sons |
| É possível definir a velocidade do metrônomo dentro do intervalo de 1 a 300 bpms | Aprovado | -- |

| Caso de teste | Entrada | Saída esperada | Resultado | Comentário |
|-------------|-----------|------------|------------|------------|
| CT1 | 10 | Válido | Aprovado  | --
| CT2 | 20 | Válido | Aprovado  | --
| CT3 | 150 | Válido | Aprovado  | --
| CT4 | 299 | Válido | Aprovado  | Metrônomo "engasga" com uma velocidade muito alta
| CT5 | 300 | Válido | Aprovado  | Metrônomo "engasga" com uma velocidade muito alta

**Casos de teste para "numerador" do compasso (função `Compasso.setQuantidadeBatidas`)**

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
|  O usuário só pode selecinar os valores do numerador válidos e pré-determinados pelo [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR)) | Reprovado  | É possível selecionar valores inválidos |

| Caso de teste | Entrada | Saída esperada | Resultado | Comentário |
|-------------|-----------|------------|------------|------------|
| CT1 | 1 | Válido | Aprovado | --
| CT2 | 2 | Válido | Aprovado | --
| CT3 | 4 | Válido | Aprovado | --
| CT4 | 8 | Válido | Aprovado | --
| CT5 | 16 | Válido | Aprovado | --

**Casos de teste para "denominador" do compasso**

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
|  O usuário só pode selecinar os valores do denominador válidos e pré-determinados pelo [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR)) | Aprovado | -- |

| Caso de teste | Entrada | Saída esperada | Resultado | Comentário |
|-------------|-----------|------------|------------|------------|
| CT1 | 2 | Válido |  |
| CT2 | 4 | Válido |  |
| CT3 | 16 | Válido |  |
| CT4 | 32 | Válido |  |

**Casos de teste de integração**

| Caso de teste | Entrada | Saída esperada | Resultado | Comentário |
|-------------|-----------|------------|------------|------------|
| CT1 | 10,1,2 | Válido |  |
| CT2 | 20,5,4 | Válido |  |
| CT3 | 150,8,6 | Válido |  |
| CT4 | 290,2,32 | Válido |  |
| CT5 | 11,3,32 | Válido |  |
| CT6 | 13,15,2 | Válido |  |
| CT7 | 12,15,32 | Válido |  |
| CT8 | 299,1,2 | Válido |  |
| CT9 | 290,15,2 | Válido |  |
| CT10 | 300,16,32 | Válido |  |

## 3. Comentários adicionais

* O denominador do sistema possui apenas a interface gráfica, sua funcionalidade não está implementada;
* As batidas do programa acontecem em intervalos irregulares quando acionadas em uma velocidade mais elevada;