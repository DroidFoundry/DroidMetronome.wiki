<!-- Template do Documento de análise de viabilidade e riscos versão em Markdown-->
\<Nome do Projeto\>
===================

*[Observação: O template a seguir é fornecido para uso com o Rational Unified Process (RUP). O texto exibido entre colchetes e em itálico foi incluído para orientar o autor e deve ser excluído antes da publicação do documento. Qualquer parágrafo inserido após esse estilo deverá ser definido automaticamente como normal.]*

Índice Analítico
----------------

* 1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)
    * 1.4 [Referências](#14-referências)
    * 1.5 [Visão Geral](#15-visão-geral)
* 2. [Análise de viabilidade e riscos](#2-análise-de-viabilidade-e-riscos)
    * 2.1 [Tipos de classificações](#21-tipos-de-classificações)
        * 2.1.1 [Quanto a viabilidade](#211-quanto-a-viabilidade)
        * 2.1.1 [Quanto aos custos](#212-quanto-aos-custos)
    * 2.2 [Análise de impacto](#22-análise-de-impacto)

Documento de Viabilidade e Riscos
--------------------------------------

## 1. Introdução

*[A introdução do Plano de Gerenciamento de Configuração  oferece uma visão geral de todo o documento. Ela inclui a finalidade, o escopo, as definições, os acrônimos, as abreviações, as referências e uma visão geral deste Plano de Gerenciamento de Configuração.]*

### 1.1 Finalidade

*[Especifique a finalidade deste Plano de Gerenciamento de Configuração.]*

### 1.2 Escopo

*[Uma breve descrição do escopo deste Plano de Gerenciamento de Configuração; o modelo ao qual ele está associado e tudo o que é afetado ou influenciado por este documento.]*

### 1.3 Definições, Acrônimos e Abreviações

*[Esta subseção apresenta as definições de todos os termos, acrônimos e abreviações necessários para a correta interpretação do Plano de Gerenciamento de Configuração.  Essas informações podem ser fornecidas mediante referência ao Glossário do projeto.]*

### 1.4 Referências

*[Esta subseção apresenta uma lista completa de todos os documentos mencionados no Plano de Gerenciamento de Configuração. Identifique os documentos por título, número de relatório (se aplicável), data e organização responsável pela publicação. Especifique as fontes a partir das quais as referências podem ser obtidas. Essas informações podem ser fornecidas por um anexo ou outro documento.]*

### 1.5 Visão Geral

*[Esta subseção descreve o conteúdo restante do Plano de Gerenciamento de Configuração e explica como o documento está organizado.]*

## 2. Gerenciamento de Configuração de Software

### 2.1 Tipos de classificações

#### 2.1.1 Quanto a viabilidade

Classificação de viabilidade, cada atributo possui um valor aonde no final será definido como Viável, Parcialmente viável e inviável.

| Atributo quanto ao tempo | Valor   |
|--------------------------|---------|
|    Longo                 |    4    |
|    Médio                 |    3    |
|    Curto                 |    1    |
|    Atrasado              |   0.5   |

Resultado do Atributo "Tempo" : 

| Atributo quanto ao tipo de modificação | Valor   |
|----------------------------------------|---------|
|    Corrigir funcionalidades            |    3    |
|    Melhorar funcionalidades            |    2    |
|    Acrescentar funcionalidade          |    1    |

Resultado do atributo "Tipo de modificação : 

| Atributo quanto ao risco               | Valor   |
|----------------------------------------|---------|
|    Modificação em funções essenciais   |    3    |
|    Modificação em funções secundárias  |    2    |
|    Modificação em funções opcionais    |    1    |

Resultado do atributo "Risco" : 

A classificação final é dada pelo produto dos resultados obtidos nos atributos acima.

| Tipo de viabilidade                    | Valor total |
|----------------------------------------|-------------|
|    Viável                              |   9 - 36    |
|    Parcialmente Viável                 |   2 - 8     |
|    Inviável                            | abaixo de 2 |  

Resultado de viabilidade: 

#### 2.1.2 Quanto aos custos

| Atributo quanto ao tipo de modificação | Valor |
|----------------------------------------|-------|
|    Corrigir funcionalidades            |  3    |
|    Melhorar funcionalidades            |  2    |
|    Acrescentar funcionalidade          |  1    |

Resultado do atributo "Tipo de modificação : 

| Atributo quanto ao risco               | Valor   |
|----------------------------------------|---------|
|    Modificação em funções essenciais   |    3    |
|    Modificação em funções secundárias  |    2    |
|    Modificação em funções opcionais    |    1    |

Resultado do atributo "Risco" : 

A classificação final é dada pelo produto dos resultados obtidos nos atributos acima.

|    Tipo de custo                       | Valor total |
|----------------------------------------|-------------|
|    Alto custo                          |   9 - 4     |
|    Médio custo                         |   2 - 3     |
|    Baixo custo                         |     1       |

Resultado de custo :

Manutenções com alto e médio custo devem implementar níveis de testes maiores, enquanto que manutenções de baixo custo devem implementar testes mais simples, voltado para as funções principais do teste, pois Manutenções com alto custo também necessitarão um intervalo de tempo maior.

### 2.2 Análise de impacto

* Descrição da manutenção: 
* Áreas modificadas:
* Outras áreas afetadas: [áreas que fazem referência as áreas modificadas]  