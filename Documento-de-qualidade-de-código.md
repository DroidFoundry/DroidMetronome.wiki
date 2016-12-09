Documento de qualidade de código
=================================

<small>Sumário</small>
======================

<!-- MDTOC maxdepth:2 firsth1:0 numbering:0 flatten:0 bullets:1 updateOnSave:1 -->

- [1. Introdução](#1-introdução)   
   - [1.1 Objetivo](#11-objetivo)   
   - [1.2. Referências](#12-referências)   
- [2. Regras de qualidade](#2-regras-de-qualidade)   

<!-- /MDTOC -->

## 1. Introdução

Este *Documento de qualidade de código* define o conjunto de regras e métricas que deverão ser utilizadas para a construção e manutenção do **DroidMetronome**.

### 1.1 Objetivo

Com o objetivo de garantir a qualidade e padronização do código feito por todos os contribuidores, este documento, feito na forma de um guia de boas-práticas de construção de software, deve ser lido e as regras aqui definidas deverão ser aplicadas por todos os contribuidores.

### 1.2. Referências

<h6 id="cite-ref-1"/>
###### 1. SUN MICROSYSTEMS, INC. Java Code Conventions September 12, 1997. Disponível em: http://www.oracle.com/technetwork/java/codeconventions-150003.pdf. Acesso em: 09. dez. 2016.

<h6 id="cite-ref-2"/>
###### 2. GIGA. Java Code Conventions (em português). Disponível em: http://blog.desenvolvedor.org/java-code-conventions. Acesso em: 08 dez. 2016.


## 2. Regras de qualidade

#### Regra 1
Constantes e “números mágicos” serão definidas no arquivo string.xml.
##### Métrica de Validação
O scanner do sonar não deverá identificar números mágicos.
#### Regra 2
Todos os métodos serão comentados seguindo o java doc e deverão ser especificados seus parâmetros de entrada e suas saídas.
##### Métrica de Validação
O scanner do sonar deverá identificar no mínimo 80% de documentação oficial em todos os arquivos exibidos em Public documented API.
#### Regra 3
Todos os métodos, incluindo  setters, deverão possuir validação para as suas entradas de forma a prevenir a propagação de erros.
##### Métrica de Validação
Durante a execução dos  casos de testes de unidade deverão ser testados entradas nulas e inválidas.
#### Regra 4.1
Classes “Gêmeas” (classes com exatamente a mesma estrutura) deverão ser transformadas em Enums ou deverão herdar de uma superclasse em comum.
##### Métrica de Validação
O scanner do sonar deverá identificar no máximo 5% de duplicidade no código.
#### Regra 4.2
Classes em comum deverão ser agrupadas por meio de uma interface  garantindo o baixo acoplamento das classes com o resto do código.
##### Métrica de Validação
O scanner do sonar deverá identificar no máximo 5% de duplicidade no código.
#### Regra 5
Cada classe deverá ser responsável por suas próprias funções (Padrão Strategy) de forma a garantir o baixo acoplamento e a alta coesão.
#### Regra 6
Interface gráfica deve utilizar o padrão Google Material Design
#### Regra 7
Os casos de testes definidos deverão possuir uma cobertura de no mínimo 90%.
##### Métrica de Validação
O scanner do sonar deverá identificar a existência dessa cobertura.
#### Regra 8
Bugs e vulnerabilidades de segurança NÃO serão tolerados.
##### Métrica de Validação
O scanner do sonar não deverá atribuir nenhum problema encontrado para as abas  Reliability e Security.
#### Regra 9
Odores de código só serão considerados se corresponderem a no máximo 0.5% do total de linhas do software.
##### Métrica de Validação
O scanner do sonar deverá identificar a existência dessa cobertura.
