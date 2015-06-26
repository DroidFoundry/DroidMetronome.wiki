DroidMetronome
===================
Índice Analítico
----------------
* 1. [Introdução](#1-introdução)
    * 1.1 [Finalidade](#11-finalidade)
    * 1.2 [Escopo](#12-escopo)
    * 1.3 [Definições, Acrônimos e Abreviações](#13-definições-acrônimos-e-abreviações)
    * 1.4 [Referências](#14-referências)
    * 1.5 [Visão Geral da Manutenção](#15-visão-geral-da-manutenção)
* 2. [Equipe e Papéis](#2-equipe-e-papéis)
* 3. [Estimativas e Análise de Recursos](#3-estimativas e análise de recursos)
* 4. [Componentes do Processo](#4-componentes-do-processo)
* 5. [Cronograma, Datas e Prazos](#5-cronograma,-datas-e-prazos)
* 6. [Descrição das Atividades](#6-descrição-das-atividades)
    * 6.1 [Criar plano de manutenção](#61-criar-plano-de-manutenção)
    * 6.2 [Aprovar mudança](#62-aprovar-mudança)
    * 6.2.1 [Planejar mudança](#621-planejar-mudança)
    * 6.2.2 [Registro de inviabilidade](#622-registro-de-inviabilidade)
    * 6.3 [Executar mudança](#63-executar-mudança)
    * 6.4 [Monitoramento](#64-monitoramento)
    * 6.5 [Revisão e aprovação](#65-revisão-e-aprovação)
* 7. [Estrutura Analítica de Projeto](#7-estrutura-analítica-de-projeto)
* 8. [Avaliação da Manutenção](#8-avaliação-da-manutenção)
* 9. [Transição](#9-transição)
    * 9.1 [Transição interna](#91-transição-interna)
    * 9.2 [Transição externa](#92-transição-externa)

Plano de Manutenção
------------------------------------

## 1. Introdução
O plano de manutenção tem por objetivo controlaras mudanças realizadas de forma a gerar um produto com a máxima qualidade por meio de análise de viabilidade e riscos.
Este plano foi desenvolvido com base nas normas de manutenção de software : ISO 15504 e ISO 12207 (manutenção no ciclo de vida).

### 1.1 Finalidade
O objetivo do processo de manutenção é gerenciar as modificações no projeto ,de forma a garantir a máxima qualidade do produto.

### 1.2 Escopo
Um metrônomo é um relógio que mede o tempo andamento musical produzindo pulsos de duração regular, ele pode ser utilizado para fins de estudo ou interpretação musical. O projeto visa a produção de um metrônomo eletrônico em formato de aplicativo para celulares Android. Produto direcionado para músicos, cujo o problema é solucionar o treinamento, aprendizado e execução de músicas com um padrão desejável.

O DroidMetronome é uma aplicação android que tem como objetivo facilitar todas as necessidades dos seus usuários em questão de compasso e ritmo musical.

Deverá ser possível definir tipos diferentes de compassos, definir velocidade dos compassos, escolha de figuras rítmicas, escolha de um tipo de som para reprodução, definição de timer para reprodução contínua, habilitar ou desabilitar opções de LED e de vibração, definir modo auto-lock e deverá fazer integração com redes sociais.

### 1.3 Definições, Acrônimos e Abreviações
* Erro e engano: Uma definição incorreta de passo, processo ou dado de ocorrência humana.
* Defeito:  Uma definição incorreta de passo, processo ou dado em um programa.
* Falha:  Incapacidade de um produto realizar uma função, ou de desempenhá-la dento de limites predefinidos.
* Manutenção: Modificações no geral, sejam elas em software ou artefatos de processo, podendo ser desde a correção de um defeito, implementação de novas funcionalidades, entrada de um novo membro ou mudanças em planos de processo.
* Release: Descrição simples de todas as modificações realizadas durante uma etapa de manutenção.

### 1.4 Referências
Templates dos documentos utilizados e gerados:
* [Template - Plano de manutenção](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE%20Plano%20de%20Manuten%C3%A7%C3%A3o)
* [Template - Documento de solicitação de mudança](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE%20Documento%20de%20Solicita%C3%A7%C3%A3o%20de%20Mudan%C3%A7a)
* [Template - Documento de análise de viabilidade e riscos](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE%20Documento%20de%20An%C3%A1lise%20de%20Viabilidade%20e%20Riscos)
* [Template - Notas de release](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE%20Notas%20de%20Release)
* [Template - Documento de migração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE%20Documento%20de%20Migra%C3%A7%C3%A3o )

### 1.5 Visão Geral da Manutenção
A manutenção inicia com o preenchimento do Documento de Solicitação de Mudanças.

A viabilidade da mudança pedida será avaliada e seus riscos levantados, todos registrados no Documento de Análise de Viabilidade e Riscos em que ,caso esta seja reprovada, uma nota é gerada avisando os interessados de que não será possível a realização do pedido. Em caso de aprovação, inicia-se a etapa do planejamento, em que os efeitos colaterais da mudança são avaliados e sua realização é elaborada.

Após a etapa de planejamento, a mudança é implementada no produto. 

Deverão ser feitos testes unitários, de integração e de sistema no software após a implementação das mudanças e seus resultados documentados nos documentos de Verificação e Validação. 

Ao final, as notas de release deverão ser feitas e entregues ao usuário.

## 2. Equipe e Papéis
Gerente de Manutenção (GMN) : 
* [Pedro Henrique Silva Farias](mailto:pedrohenriquedrim@gmail.com)

Papéis:
* Definir o plano de Manutenção.
* Implementar modificações.
* Controlar o ambiente de desenvolvimento.
* Divulgar notas de release.
* Assegurar que os demais integrantes da equipe de manutenção não se desviem das políticas e dos procedimentos de manutenção.

Mantenedores (MNT) : 

|            Nome             |            Email             |
|-----------------------------|------------------------------|
| Paulo de Oliveira Neto      | pauloesgyn@gmail.com         |
| Pedro Henrique Silva Farias | pedrohenriquedrim@gmail.com  |
| Gabriela Aimée Guimarães    | gabrielaimeeg@hotmail.com    |
| Gustavo Moraes dos Santos   | gustavo_moraiss@hotmail.com  |
| Hiago Augusto Koziel Rahmig | hiagokoziel100@gmail.com     |
| Renan Ofugi Mikami          | renangyn2010@hotmail.com     |
| Julliany Alves da Silva     | julianny.alves@hotmail.com   |

Papéis:
* Implementar modificações. 
* Documentar alterações feitas para a criação das notas de release.

## 3. Estimativas e Análise de Recursos
Para a implementação do processo de manutenção ,serão necessárias o uso de ferramentas para auxiliar os envolvidos no desenvolvimento da atividade ,tais como: 

| Nome da ferramenta | Utilidade |
|--------------------|-----------|
| Skype             | Comunicação|
| Raidcall          | Comunicação|
| Hangout           | Comunicação|
| Android Studio    | Desenvolvimento|
| Github            | Gerenciamento |

Além do comprometimento e interesse de toda a equipe envolvida.

## 4. Componentes do Processo
* Identificar e analisar todos os problemas e as mudanças necessárias para a sua solução no processo/produto.
* Executar mudanças planejadas no processo/produto.
* Realizar testes no produto, no caso de código-fonte, com o objetivo de revisar e concluir a manutenção.

## 5. Cronograma, Datas e Prazos
As atividades de manutenção terão início assim que as primeiras funcionalidades forem entregues, ou seja, primeira versão do produto concluída.

Alterações em funcionalidade já feitas devem ser acionadas pelo Documento de Solicitação de Mudança, iniciando a manutenção; seu término só poderá ser medido após a análise do pedido e a estimativa de duração for determinada. 

As primeiras funcionalidades serão entregues no dia 18/05, final da primeira sprint e, consequentemente, o início da manutenção.

## 6. Descrição das Atividades

### 6.1. Criar Plano de Manutenção
O objetivo desta atividade é gerar uma estrutura que servirá de guia para o desenvolvimento da manutenção, o Plano de Manutenção.

O Plano de Manutenção consiste em um documento que deverá especificar todas as etapas que deverão ser feitas no projeto durante a etapa de manutenção, estes artefatos serão gerados pelo Gerente de Manutenção e serão apresentados a todos os envolvidos, conforme o especificado no [Plano de Gerencia de Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o).

### 6.2 Aprovar Mudança
O inicio desta atividade ocorrerá quando uma mudança for solicitada por meio de Issues do gitHub.
A manutenção em conjunto com a gerencia de configuração formam o [comitê de controle de mudança (CCB)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o#322-comit%C3%AA-de-controle-de-mudan%C3%A7a-ccb) que tem por objetivo, analisar e decidir, com base na viabilidade na realização da mudança, se esta será ou não implementada.

Tais decisões são realizadas com reuniões entre os stakeholders e o cliente deve ser avisado caso a decisão de não implementação seja feita. Após o fim desta atividade poderão ocorrer duas possíveis atividades: Planejar Mudança ou Registro de Inviabilidade.

### 6.2.1 Planejar Mudança
O objetivo desta atividade é elaborada com base em como será implementada a mudança solicitada, ela deverá ser analisada para extrair quais os artefatos referentes a modificação, além disso deverão ser analisados os riscos, impactos, custos e viabilidade das mudanças a serem implementadas.

### 6.2.2 Registro de Inviabilidade
Existem dois possíveis cenários para uma mudança ser considerada inviável:
* Não foi possível compreender a mudança solicitada.
* A mudança solicitada foi analisada e considerada inviável.

Caso uma mudança solicitada seja considerada inviável o solicitante deverá ser notificado e a solicitação armazenada para fins de controle.

### 6.3 Executar Mudança
Está atividade é responsável pela implementação da modificação solicitada, é nela em que se realiza atividade "Monitoramento" paralelamente, de forma que desvios localizados na implementação sejam corrigidos.

### 6.4 Monitoramento
O objetivo desta atividade é analisar o resultado da modificação e garantir que está está sendo executada como planejado.

### 6.5 Revisão e Aprovação
Após o término e aprovação da implementação, a modificação é revisada e armazenada para fins de controle.

## 7. Estrutura Analítica de Projeto(EAP)
A estrutura análitica do projeto para a manutenção está dentro da EAP geral no tópico 8.![EAP geral](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Estrutura%20anal%C3%ADtica%20do%20projeto%20-%20EAP.png)

## 8. Avaliação de Manutenção
Para a avaliação da manutenção as métricas usadas serão as de "Quantidade de Manutenções Corretivas Aplicadas" e "Análise de Manutenibilidade Pós-Manutenção". 

Os pedidos de correção de funcionalidades serão realizados nas "Issues" do GitHub, separadas pela tag "solicitação de mudança"; a quantidade de Issues com a tag "solicitação de mudança" representarão a quantidade de manutenções corretivas finalizadas no produto.

Métricas : 
* A medida que essas issues aumentarem no repositório, menor será o índice de qualidade do produto desenvolvido. Essa métrica auxiliará na noção de qualidade dos produtos que estão sofrendo manutenção.
* A segunda métrica ajudará a verificar se a complexidade do produto está crescendo conforme a manutenção é feita e deverá ser levantada a cada manutenção realizada: 
**X= Sum(Tempo Modificação/Tamanho Modificação)/Qntd Modificações Realizadas**.
Ou seja, X será a soma da divisão do tempo gasto pela implementação da modificação pelo tamanho dela, dividido pela quantidade de modificações totais realizadas(Fórmula retirada da ISO 9126-2).

## 9. Transição

A transição dentro do processo de manutenção pode ser classificada de duas formas:

### 9.1 Transição interna
Uma transição interna ocorre durante todo o ciclo de vida do projeto. São ciclos de manutenção que podem ocorrer semanalmente a medida que novas mudanças são solicitadas, como definido no CCB presente dentro do [plano de gerência de configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o#322-comit%C3%AA-de-controle-de-mudan%C3%A7a-ccb). As atividades de manutenção, tais como manutenções corretivas e perfectivas em artefatos de software, podem ser realizadas logo após o autor do determinado artefato terminar de elaborar todo ou parte deste.

### 9.2. Transição externa
A transição externa é uma fase do ciclo de vida do produto que começa após a criação da baseline da primeira versão estável do produto (DroidMetronome 1.0.0).