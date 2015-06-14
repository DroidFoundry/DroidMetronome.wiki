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



## 3. Comentários adicionais

* Em relação aos [casos de teste do CSU7](#casos-de-teste-csu7-escolher-figura-rítmica), nota-se que os valores disponíveis na interface gráfica são **1, 2, 3, 4, 5, 6** e **7**. Fazendo a conversão desse número para um número de figura rítmica real, observou-se que os valores **não estão** obedecendo a regra definida no [EOR](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especificação%20de%20Objetivos%20e%20Requisitos%20(EOR)) de serem números inteiros que são *exponencial de 2* (`2^x`, sendo `x >= 1` e `x <= 5`). Ao invés disso estão sendo números *múltiplos de 4* (`2*x`, sendo `x >= 1` e `x < 8`).