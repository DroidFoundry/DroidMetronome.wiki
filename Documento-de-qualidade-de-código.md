<style>
h1, h2, h3, h4, p, th, td, li, center {font-family: Times}
th { background-color: #E9E9E9; }
h1, .markdown-preview[data-use-github-style] h1 {text-align: center; font-size: 16pt;}
h2, .markdown-preview[data-use-github-style] h2 {font-size: 14pt;}
h3, .markdown-preview[data-use-github-style] h3 {font-size: 13pt;}
h4, .markdown-preview[data-use-github-style] h4 {font-size: 12pt;}
p {text-align: justify; font-size: 12pt;}
</style>

**<center style="font-size: 12pt;">Universidade Federal de Goiás  
Instituto de Informática  
Engenharia de Software  
Técnicas Avançadas em Construção de Software</center>**

**Nomes:**
* Gustavo Moraes dos Santos. **Matrícula:** 201300288.
* Julianny Alves da Silva. **Matrícula:** 201301556.
* Paulo de Oliveira Neto. **Matrícula:** 201301569.
* Pedro Henrique Silva Farias. **Matrícula:** 201301570.
* Renan Ofugi Mikami. **Matrícula:** 201301573.

Documento de qualidade de código
=================================

<small>Sumário</small>
======================

<!-- MDTOC maxdepth:2 firsth1:0 numbering:0 flatten:0 bullets:1 updateOnSave:1 -->

- [1. Introdução](#1-introdução)   
   - [1.1 Objetivo](#11-objetivo)   
   - [1.2. Referências](#12-referências)   
- [2. Regras de qualidade](#2-regras-de-qualidade)   
   - [2.1. Nomes](#21-nomes)   
   - [2.2. Funções](#22-funções)   
   - [2.3. Comentários](#23-comentários)   
   - [2.4. Formatação](#24-formatação)   
   - [2.5. Objetos e estrutura de dados](#25-objetos-e-estrutura-de-dados)   
   - [2.6. Classes](#26-classes)   
   - [2.7. Tratamento de erros e limites](#27-tratamento-de-erros-e-limites)   
   - [2.8. Concorrência](#28-concorrência)   

<!-- /MDTOC -->

## 1. Introdução

Este *Documento de qualidade de código* define o conjunto de regras e métricas que deverão ser utilizadas para a construção e manutenção deste software.

### 1.1 Objetivo

Com o objetivo de garantir a qualidade e padronização do código feito por todos os contribuidores, este documento, feito na forma de um guia de boas-práticas de construção de software em Java baseado no *Java Code Conventions*[**⁽¹⁾**](#cite-ref-1)[**⁽²⁾**](#cite-ref-2), deve ser lido e as regras aqui definidas deverão ser aplicadas por todos os contribuidores.

### 1.2. Referências

<h6 id="cite-ref-1"/>
###### 1. SUN MICROSYSTEMS, INC. Java Code Conventions September 12, 1997. Disponível em: http://www.oracle.com/technetwork/java/codeconventions-150003.pdf. Acesso em: 09. dez. 2016.

<h6 id="cite-ref-2"/>
###### 2. GIGA. Java Code Conventions (em português). Disponível em: http://blog.desenvolvedor.org/java-code-conventions. Acesso em: 08 dez. 2016.

<h6 id="cite-ref-3"/>
###### 3. CamelCase – Wikipédia, a enciclopédia livre. Disponível em: https://pt.wikipedia.org/wiki/CamelCase. Acesso em: 08. dez. 2016.

<h6 id="cite-ref-3"/>
###### 3. ORACLE CORPORATION. Javadoc. Disponível em: http://www.oracle.com/technetwork/articles/java/index-137868.html. Acesso em: 08. dez. 2016.

<h6 id="cite-ref-4"/>
###### 4. MVC – Wikipédia, a enciclopédia livre. Disponível em: https://pt.wikipedia.org/wiki/MVC. Acesso em: 08. dez. 2016.

## 2. Regras de qualidade

### 2.1. Nomes

* **Deve-se seguir apenas uma única língua para nomeação de variáveis e métodos em todo o código-fonte do software.**
* **Deve-se seguir o padrão CamelCase[⁽³⁾](#cite-ref-3) para nomeação de variáveis e métodos em todo o código-fonte do software.**
* **Deve-se escrever em UPPERCASE (sem espaços, com subscrito entre palavras) nomes de constantes em todo o código-fonte do software.**
   * *Métrica de Validação*:
      * O SonarQube deve identificar nomes de constantes com outro padrão para nomeação de variáveis.
* **Constantes, textos no software e “números mágicos” devem ser definidos no arquivo [`strings.xml`](https://github.com/DroidFoundry/DroidMetronome/blob/master/app/src/main/res/values/strings.xml)**.
   * *Métrica de Validação*:
     * O SonarQube deve identificar números mágicos.
* **Nomes de classes devem ser substantivos comuns no singular.**
* **Nomes de classes, variáveis e métodos não devem ter mais de 30 caracteres**.

### 2.2. Funções

* **Métodos não podem ter mais de 50 linhas de código.**
* **Não deve ter elaboradas classes com trechos de código duplicados ou muito parecidos. Nesses casos, devem ser feitos *enums* (caso forem dados constantes) ou essas classes deverão herdar de uma superclasse em comum ou uma interface.**
   * *Métrica de Validação*:
     * O SonarQube deve identificar no máximo 5% de duplicidade no código.
* **Classes com métodos em comum deverão ser agrupados por meio de uma Interface  garantindo o baixo acoplamento das classes com o resto do código.**
  * *Métrica de Validação*:
    * O SonarQube deve identificar no máximo 5% de duplicidade no código.

### 2.3. Comentários

* **Todos os métodos serão comentados no padrão *Javadoc* e deverão ser especificados seus parâmetros de entrada e suas saídas.**
   * *Métrica de Validação*:
     * O SonarQube deve identificar no mínimo 80% de documentação oficial em todos os arquivos exibidos em Public documented API.
* **Não devem haver comentários de trecho de código obsoletos em novas atualizações de código (*commits*) em hipótese alguma.**

### 2.4. Formatação

* **Todos os arquivos de código-fonte devem ter identação de *4 espaços*.**
* **Estruturas de condição e repetição de único comando devem ser circundadas com *chaves* (**`{}`**).**

### 2.5. Objetos e estrutura de dados

* **Deve-se ser elaborada ou modificada a estrutura de pacotes de código-fonte respeitando os princípios do padrão *MVC*[⁽⁴⁾](#cite-ref-4)**.
* **Sempre que possível, aplicar o padrão *Strategy* para os**.

### 2.6. Classes

 * **Cada classe deve ter apenas métodos e variáveis que façam sentido no contexto daquela classe.**
 * **Toda variável de classe deve ter o modificador `private`.**
   * *Métrica de Validação*:
     * O SonarQube deve identificar a existência de variáveis com modificadores `public`.

### 2.7. Tratamento de erros e limites

* **Todos os métodos, incluindo *setters*, deverão possuir validação para as suas entradas de forma a prevenir a propagação de erros.**
   * *Métrica de Validação*:
     * Durante a execução dos  casos de testes de unidade deverão ser testados entradas nulas e inválidas.
* **Criar uma classe e/ou interface intermediando uma dependência (código de terceiros) e o código do software.**
* **Bugs e vulnerabilidades de segurança não deverão ser propagados para a branch `master`.**

Documento disponível também no link: https://github.com/DroidFoundry/DroidMetronome/wiki/Documento-de-qualidade-de-c%C3%B3digo
