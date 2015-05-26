<!-- Plano de teste: um dos documentos que compõem o processo de verificação e validação-->

Plano de Verificação e Validação
=================================
Índice Analítico
----------------

* 1. [Objetivo](#1-objetivos)
* 2. [Definições, acrônimos e abreviações](#2-definições-acrônimos-e-abreviações)
* 3. [Referências](#3-referências)
* 4. [Artefatos e Métodos](#4-artefatos-e-métodos)
* 5. [Procedimentos dos Métodos](#5-procedimentos-dos-métodos)	
* 6. [Ferramentas e Ambiente](#6-ferramentas-e-Ambiente)
* 7. [Equipe e Responsável](#7-equipe-e-responsável)
* 8. [Cronograma](#8-cronograma)

Plano de Verificação e Validação
------------------------------------

## 1. Objetivos

O plano de verificação e validação visa prover um padrão mínimo de requisitos que seja escopo do processo de verificação e validação, tendo como artefatos gerados no processo de verificação e validação, alem desse plano, deverão ser geradas os seguintes artefatos:

| Artefatos gerados |
|-------------------|
| [Documento de procedimentos (EOR)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20procedimentos%20(EOR)) |
| [Relatório de resultados (EOR)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Resultados%20(EOR)) |
| [Documento de procedimentos (DAS)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20procedimentos%20(DAS)) | 
| [Relatório de resultados (DAS)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Resultados%20(DAS)) |
| [Documento de procedimentos (Diagrama de Classes)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Procedimentos%20(Diagrama%20de%20Classes)) |
| [Relatório de resultados (Diagrama de Classes)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Resultados%20(Diagrama%20de%20Classes)) |
| [Documento de procedimentos (Diagrama de componentes)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20procedimentos%20(Diagrama%20de%20componentes)) |
| [Relatório de resultados (Diagrama de componentes)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Resultados%20(Diagrama%20de%20Componentes)) |
| [Documento de procedimentos (Casos de uso)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20procedimentos%20(Casos%20de%20uso)) |
| [Relatório de resultados (Casos de uso)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Resultados%20(Casos%20de%20Uso)) |
| Documento de procedimentos (Casos de teste unitário) |
| Relatório de resultados (Casos de teste unitário) |
| Documento de procedimentos (Casos de teste de integração) |
| Relatório de resultados (Casos de teste de integração)] |
| Documento de procedimentos (Casos de teste de sistema)] |
| Relatório de resultados (Casos de teste de sistema)] |

## 2. Definições, acrônimos e abreviações

**Validação**: confirmação, por exame e fornecimento de evidência objetiva, de que os requisitos específicos, para um determinado uso pretendido, são atendidos.

**Verificação**: confirmação, por realização de exames, análise e fornecimento de evidências, que os requisitos estão realmente sendo atendidos.

**Produto**: qualquer artefato associado à execução de um processo que se pretende entregar ao cliente ou usuário final.

**Componente de produto**: parte do produto final ou algo usado no seu desenvolvimento que faz parte da entrega.
Ambiente operacional: ambiente de funcionamento, ou de uso, do produto em questão.

**Teste**: método de garantia da qualidade do produto, consiste em sua análise dinâmica, ou seja, na sua execução com o objetivo de verificar a presença de defeitos e aumentar a confiança de que o produto esteja correto.

**Requisitos**: propriedades que um software deve ter para atender um problema em especial, descreve o entendimento dos objetivos dos usuários e traduzir esses objetivos em funcionalidades do sistema.

**Métrica**: identifica e mede os principais parâmetros que afetam o desenvolvimento de software, indicação quantitativa de algum item específico através de uma unidade de medida padronizada.

## 3. Referências
* [Documento de Objetivos e Requisitos(EOR)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Especifica%C3%A7%C3%A3o%20de%20Objetivos%20e%20Requisitos%20(EOR))
* [Documento de Arquitetura de Software(DAS)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento%20de%20Arquitetura%20de%20Software%20(DAS))
* [Diagrama de classes](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_DiagramaDeClasses.png)
* [Diagrama de casos de uso](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Projeto/anexos/DroidMetronome_Diagrama%20de%20caso%20de%20uso.png)
* [Diagrama de componentes]
(https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Diagrama%20De%20Componentes.jpg)

## 4. Artefatos e Métodos
* Todos os artefatos citados abaixo estão em ordem decrescente de prioridade.
* A numeração de cada método é representado pelo ID de cada método descrito no 	[procedimentos dos métodos](#5-procedimentos-dos-métodos)

| Artefatos | Método |
|-----------|--------|
| Documento de Objetivos e Requisitos(EOR) | 1, 5, 6 |
| Documento de Arquitetura | 1, 5, 6 |
| Diagrama de Componentes | 1, 6 |
| Diagrama de Classes | 1, 6 |
| Caso de Uso | 1, 6 |
| Código fonte | 1, 2, 3, 4 |
| APK | 1, 2, 3, 4 |
| Relatório de Monitoramento | 1, 5, 6 |

## 5.Procedimentos dos Métodos

|  Nome do método   |            Revisão por pares          | 
|-------------------------|------------------------------------------------------------------------|
| ID | 1 |
| Objetivo do método | Garantir a veracidade e qualidade dos testes. |
| Procedimento            | Todo tipo necessário de verificação/validação executado em certo artefato, será também testada por outro integrante da equipe. | 
| Ferramentas necessárias | Isento |
| Critérios de Êxito:     | Todos os documentos analisados e comprovados por dois integrantes do grupo |
| Considerações Especiais: | Isento |

| Nome do método      | Teste Unitário | 
|-------------------------|------------------------------------------------------------------------|
| ID | 2 |
| Objetivo do método | Realização de testes, para averiguar defeitos no software (nível de componentes) |
| Procedimento            | Realizar teste de unidade (menor componente testável do sistema)  | 
| Ferramentas necessárias | Junit
| Critérios de Êxito:     | Não identificação de falha e/ou defeito no conjunto de testes unitários realizados |
| Considerações Especiais: | Isento |

| Nome do método      | Teste de integração | 
|-------------------------|------------------------------------------------------------------------|
| ID | 3 |
| Objetivo do método | Realização de testes, para averiguar defeitos no software (combinação de módulos, de componentes unitários) |
| Procedimento            | Realizar teste de integração (módulos pequenos agurpados em componentes)  | 
| Ferramentas necessárias | Junit
| Critérios de Êxito:     | Não identificação de falha e/ou defeito no conjunto de testes integração realizados |
| Considerações Especiais: | Método que antecede o teste de sistema e precede o teste unitário.|

| Nome do método      | Teste de sistema | 
|-------------------------|------------------------------------------------------------------------|
| ID | 4 |
| Objetivo do método | Verificar qualidade dos testes e seus requisitos em um ambiente de produção, no âmbito de harware e software |
| Procedimento            | Realizar teste de requisitos funcionais e algumas não funcionais, com maior preocupação com os aspectos gerais do sistema | 
| Ferramentas necessárias | Junit
| Critérios de Êxito:     | Não identificação de falha e/ou defeito no conjunto de testes de sistema realizados |
| Considerações Especiais: | Teste de caixa preta |

| Nome do método      | Verificação de coerência, coesão, legibilidade e conflitos | 
|-------------------------|------------------------------------------------------------------------|
| ID | 5 |
| Objetivo do método | Verificar se o conteúdo do artefato possui coesão textual, coerência, facilidade de leitura e se não possui qualquer tipo de conflito de informações |
| Procedimento            | Realizar análise de coerência, coesão das informações no conteúdo do artefato | 
| Ferramentas necessárias | Isento |
| Critérios de Êxito:     | Não-ambiguidade no texto, sem repetições desnecessárias, sem contradição de informações, verbos vagos |
| Considerações Especiais: | Isento |

| Nome do método      | Verificação de conformidade | 
|-------------------------|------------------------------------------------------------------------|
| ID | 6 |
| Objetivo do método | Analisar se o conteúdo do artefato está em conformidade com o planejado |
| Procedimento            | Verificar se as informações contidas no artefato não-codigo estão corretas | 
| Ferramentas necessárias | Isento |
| Critérios de Êxito:     | Informações corretas |
| Considerações Especiais: | Isento |

## 6. Ferramentas e Ambiente
* O principal ambiente de desenvolvimento que será utilizado para realizar os procedimentos de verificação e validação será Android Studio,
sendo os artefatos gerados, depositados e monitorados na ferramenta de configuração Github.
* Pode haver ferramentas não utilizadas.
 
* Junit (Android testing framework)
   * Suíte de teste baseadas eh Junit.
   * Disponibilização do Monkeyrunner: API para dis.
* Mokito
   * teste utilizando mocks.

## 7. Equipe e Responsável

| Equipe de verificação e validação | Responsável |
|-----------------------------------|-------------|
| Renan Ofugi Mikami | Gerente de verificação e validação e tester |
| Gabriela Aimée Guimarães | tester |
| Gustavo Moraes dos Santos | tester |
| Hiago Augusto Koziel Rahmig | tester |
| Paulo de Oliveira Neto | tester |
| Pedro Henrique Silva Farias | tester |
| Julianny Alves da Silva | tester |

## 8. Cronograma
A tabela abaixo especifica as datas de entrega dos registros da execução e dos procedimentos realizados nas atividades de V&V para a primeira sprint, baseados no Plano de Projeto.

| Artefatos | Documento de Procedimentos | Relatório de Resultados | Responsável |
|-----------|----------------------------|-------------------------|-------------|
| Documento de Objetivos e Requisitos(EOR) | 16/05 | 17/05 | Gustavo Moraes dos Santos e Pedro Henrique Silva Farias |
| Documento de Arquitetura | 16/05 | 17/05 | Pedro Henrique Silva Farias e Gabriela Aimée Guimarães |
| Diagrama de Componentes | 16/05 | 17/05 | Paulo de Oliveira Neto e Renan Ofugi Mikami |
| Diagrama de Classes | 16/05 | 17/05 | Gabriela Aimée Guimarães e Hiago Augusto Koziel Rahmig |
| Caso de Uso | 16/05 | 17/05 | Renan Ofugi Mikami e Julianny Alves da Silva |
| Teste Unitário | 16/05 | 17/05 | Pedro Herique Silva Farias e Julianny Alves da Silva |
| Teste de Integração | 16/05 | 17/05 | Renan Ofugi Mikami e Hiago Augusto Koziel Rahmig |
| Teste de Sistema | 16/05 | 17/05 | Paulo de Oliveira Neto e Gabriela Aimée Guimarães |
| APK | 16/05 | 17/05 | Renan Ofugi Mikami e Gustavo Moraes dos Santos |
| Relatório de Monitoramento | 16/05 | 17/05 | Hiago Augusto Koziel Rahmig e Julianny Alves da Silva |