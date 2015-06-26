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
* 3. [Ferramentas e recursos](#3-ferramentas-e-recursos)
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
* 10. [Marcos de Transição](#10-marcos-de-transição)

Plano de Manutenção
------------------------------------

## 1. Introdução
O plano de manutenção tem por objetivo controlar as mudanças realizadas de forma a gerar um produto com a máxima qualidade por meio de análise de viabilidade e riscos.
Este plano foi desenvolvido com base nas normas de manutenção de software : ISO 15504 e ISO 12207 (manutenção no ciclo de vida).

### 1.1 Finalidade
O objetivo do processo de manutenção é fornecer suporte de baixo custo para o software e seus entregáveis.

### 1.2 Escopo
O processo de manutenção descrito neste plano de projeto desenvolveu uma estratégia de manutenção de forma a gerenciar as modificações e migrações de produtos. Este processo identifica e atualiza o impacto das alterações realizadas no sistema e na documentação. As atualizações de produtos que são geradas são encaminhadas para o ambiente do cliente descrito no [Plano de Gerência de Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano-de-Gerência-de-Configuração). Este processo trata ainda da comunicação à todos os stakeholders afetados, sendo que toda modificação realizada é comunicada aos stakeholders conforme o planejamento de comunicação descrito no [Plano de Projeto](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano-de-Projeto-(Scrum)) e na seção 3 deste documento.

### 1.3 Definições, Acrônimos e Abreviações
* Erro e engano: Uma definição incorreta de passo, processo ou dado de ocorrência humana.
* Defeito:  Uma definição incorreta de passo, processo ou dado em um programa.
* Falha:  Incapacidade de um produto realizar uma função, ou de desempenhá-la dento de limites predefinidos.
* Manutenção: Modificações no geral, sejam elas em software ou artefatos de processo, podendo ser desde a correção de um defeito, implementação de novas funcionalidades, entrada de um novo membro ou mudanças em planos de processo.
* *Issues*: *issues* são uma ótima maneira de manter o controle de tarefas, melhorias e bugs em projetos de software. Eles são uma espécie de e-mail, exceto que eles podem ser compartilhados e discutidos com o resto da equipe. No nosso projeto, *issues* são usadas como *Documentos de Solicitação de Mudança*.
* Notas de release: Descrição simples de todas as modificações realizadas durante uma etapa de desenvolvimento/manutenção do produto de software.

### 1.4 Referências
Templates dos documentos utilizados e gerados:
* [Template - Plano de manutenção](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE Plano de Manutenção)
* [Template - Documento de solicitação de mudança](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE Documento de Solicitação de Mudança)
* [Template - Documento de análise de viabilidade e riscos](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE Documento de Análise de Viabilidade e Riscos)
* [Template - Notas de release](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE Notas de Release)
* [Template - Documento de migração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE Documento de Migração)


### 1.5 Visão Geral da Manutenção
A manutenção inicia com o recebimento de uma *issue* de Solicitação de Mudanças.

A viabilidade da mudança pedida será avaliada e seus riscos levantados, todos registrados no Documento de Análise de Viabilidade e Riscos (como um comentário da *issue*) em que, caso esta seja reprovada, uma nota é gerada avisando os interessados de que não será possível a realização do pedido. Em caso de aprovação, inicia-se a etapa do planejamento da mudança, em que os efeitos colaterais da mudança são avaliados e sua realização é elaborada.

Após a etapa de planejamento, a mudança é implementada no produto.

Deverão ser feitos testes unitários, de integração, de sistema e de regressão no software após a implementação das mudanças e seus resultados documentados nos documentos de Verificação e Validação.

Ao final, juntamente com a Gerência de Configuração, as notas de release deverão ser feitas e lançadas em uma nova *release* ao usuário.

## 2. Equipe e Papéis
Gerente de Manutenção (GMN) :
* [Pedro Henrique Silva Farias](mailto:pedrohenriquedrim@gmail.com)

Papéis:
* Definir o plano de Manutenção.
* Analisar e implementar modificações.
* Controlar o ambiente de desenvolvimento.
* Divulgar notas de release.
* Assegurar que os demais integrantes da equipe de manutenção não se desviem das políticas e dos procedimentos de manutenção.

Mantenedores (MNT) :

|            Nome             |             Email             |
|-----------------------------|-------------------------------|
| Pedro Henrique Silva Farias | <pedrohenriquedrim@gmail.com> |
| Gabriela Aimée Guimarães    | <gabrielaimeeg@hotmail.com>   |
| Gustavo Moraes dos Santos   | <gustavo_moraiss@hotmail.com> |

Papéis:
* Implementar modificações.
* Documentar alterações feitas para a criação das notas de release.

## 3. Ferramentas e Recursos
Para a implementação do processo de manutenção ,serão necessárias o uso de ferramentas para auxiliar os envolvidos no desenvolvimento da atividade ,tais como:

| Nome da ferramenta | Utilidade |
|--------------------|-----------|
| Skype              | Comunicação|
| Hangout            | Comunicação|
| Android Studio     | Desenvolvimento|
| Github             | Gerenciamento de Configuração e de Projeto |
| waffle.io          | Gerenciamento de Projeto |

Além do comprometimento e interesse de toda a equipe envolvida.

## 4. Componentes do Processo
* Identificar e analisar todos os problemas e as mudanças necessárias para a sua solução no processo/produto.
* Executar mudanças planejadas no processo/produto.
* Realizar testes no produto, no caso de código-fonte, com o objetivo de revisar e concluir a manutenção.

## 5. Cronograma, Datas e Prazos
As atividades de manutenção terão início assim que as primeiras funcionalidades forem entregues, ou seja, primeira versão do produto concluída.

Alterações em funcionalidade já feitas devem ser acionadas pelo Documento de Solicitação de Mudança, iniciando a manutenção; seu término só poderá ser medido após a análise do pedido e a estimativa de duração for determinada.

As datas de entregas de cada mudança são determinadas na etapa de planejamento da mudança, uma vez que depende do tipo, tempo, custo, equipe e tamanho da mudança.

## 6. Descrição das Atividades

### 6.1. Criar Plano de Manutenção
O objetivo desta atividade é gerar uma estrutura que servirá de guia para o desenvolvimento da manutenção, o Plano de Manutenção.

O Plano de Manutenção consiste em um documento que deverá especificar todas as etapas que deverão ser feitas no projeto durante a etapa de manutenção, estes artefatos serão gerados pelo Gerente de Manutenção e serão apresentados a todos os envolvidos, conforme o especificado no [Plano de Gerencia de Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o).

### 6.2 Aprovar Mudança
O inicio desta atividade ocorrerá quando uma mudança for solicitada por meio de uma nova *issue* no repositório do projeto no [GitHub](https://github.com/gabrielaimeeg/DroidMetronome/issues).
A manutenção em conjunto com a Gerência de Configuração e a Gerência de Projeto formam o [Comitê de Controle de Mudança (CCB)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o#322-comit%C3%AA-de-controle-de-mudan%C3%A7a-ccb) que tem por objetivo, analisar e decidir, com base na viabilidade na realização da mudança, se esta será ou não implementada.

Tais decisões são realizadas com reuniões entre os integrantes do comitê e todos os integrantes da equipe devem ser avisados caso a decisão de não implementação seja feita. Após o fim desta atividade poderão ocorrer duas possíveis atividades: Planejar Mudança ou Registro de Inviabilidade.

### 6.2.1 Planejar Mudança
O objetivo desta atividade é elaborada com base em como será implementada a mudança solicitada, ela definirá os responsáveis pela mudança e suas tarefas, sendo definido o papel de cada integrante e qual ou quais artefatos fica(m) responsável(veis) por cada integrante. A fase de planejamento também define as datas de entrega das tarefas e dos artefatos.

### 6.2.2 Registro de Inviabilidade
Existem dois possíveis cenários para uma mudança ser considerada inviável:
* Não foi possível compreender a mudança solicitada.
* A mudança solicitada foi analisada e considerada **inviável**.

Caso uma mudança solicitada seja considerada inviável o solicitante deverá ser notificado e a solicitação armazenada para fins de controle (*issue* fechada).

### 6.3 Executar Mudança
Está atividade é responsável pela implementação da modificação solicitada, é nela em que se realiza atividade "Monitoramento" paralelamente, de forma que desvios localizados na implementação sejam corrigidos.

### 6.4 Monitoramento
O objetivo desta atividade é analisar o resultado da modificação e garantir que está está sendo executada como planejado.

### 6.5 Revisão e Aprovação
Após o término e aprovação da implementação, a modificação é revisada e armazenada para fins de controle (a *issue* de solicitação de mudança correspondente à mudança é "fechada").

## 7. Estrutura Analítica de Projeto(EAP)
A estrutura análitica do projeto para a manutenção está dentro da EAP geral no tópico 8.![EAP geral](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Estrutura%20anal%C3%ADtica%20do%20projeto%20-%20EAP.png)

## 8. Avaliação de Manutenção
Para a avaliação da manutenção as métricas usadas serão as de "Quantidade de Manutenções Corretivas Aplicadas" e "Análise de Manutenibilidade Pós-Manutenção".

Os pedidos de correção de funcionalidades serão realizados nas "*issues*" do GitHub, separadas pela tag "***solicitação de mudança***"; a quantidade de *issues* com a tag "solicitação de mudança" representarão a quantidade de manutenções corretivas finalizadas no produto.

Métricas :
*[A classificação de viabilidade verifica a viabilidade de uma mudança com base em atributos previamente estabelecidos, cada atributo possui um critério de avaliação que é utilizado para a adequação, o valor estipulado para a realização da mudança definido no [waffle.io](http://waffle.io/gabrielaimeeg/DroidMetronome) (parâmetro "Size") é obtido com uma métrica aonde no final o ****produto**** entre os atributos será definido como ****viável****, ****parcialmente viável****, ****Dificilmente viável**** e ****inviável****.]*
As métricas estão estabelecidas no [Template de análise de riscos e viabilidade](https://github.com/gabrielaimeeg/DroidMetronome/wiki/TEMPLATE-Documento-de-An%C3%A1lise-de-Viabilidade-e-Riscos)

## 9. Transição

A transição dentro do processo de manutenção pode ser classificada de duas formas:

### 9.1 Transição interna
Uma transição interna ocorre durante todo o ciclo de vida do projeto. São ciclos de manutenção que podem ocorrer semanalmente a medida que novas mudanças são solicitadas no **CCB** (Comitê de Controle de Mudanças), definido dentro do [Plano de Gerência de Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o#322-comit%C3%AA-de-controle-de-mudan%C3%A7a-ccb). As atividades de manutenção, tais como manutenções corretivas e perfectivas em artefatos de software, podem ser realizadas logo após o autor do determinado artefato terminar de elaborar todo ou parte deste.

### 9.2. Transição externa
A transição externa é uma fase do ciclo de vida do produto que começa após a criação da baseline da primeira versão estável do produto (DroidMetronome 1.0.0). São pequenas iterações do processo de desenvolvimento de software inteiro que acontecem para atender possíveis novas solicitações de mudança, podendo ser mudanças corretivas ou perfectivas.

## 10. Marcos de Transição
Os marcos de transição interna são os commits que implementam mudanças (commit que referencia uma issue). 
O marco de transição externa é o lançamento de uma nova versão de patch do produto de software.