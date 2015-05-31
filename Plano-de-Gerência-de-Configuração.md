DroidMetronome
===================

Índice Analítico
----------------

* 1. [Introdução e Finalidade](#1-introdução-e-finalidade)
    * 1.1 [Definições, Acrônimos e Abreviações](#11-definições-acrônimos-e-abreviações)
    * 1.2 [Referências](#12-referências)
    * 1.3 [Visão Geral](#13-visão-geral)
* 2. [Gerenciamento de Configuração de Software](#2-gerenciamento-de-configuração-de-software)
    * 2.1 [Organização, Responsabilidades e Interfaces](#21-organização-responsabilidades-e-interfaces)
    * 2.2 [Ferramentas, Ambiente e Infra-estrutura](#22-ferramentas-ambiente-e-infra-estrutura)
* 3. [O Programa de Gerenciamento de Configuração](#3-o-programa-de-gerenciamento-de-configuração)
    * 3.1 [Identificação da Configuração](#31-identificação-da-configuração)
        * 3.1.1 [Métodos de Identificação](#311-métodos-de-identificação)
        * 3.1.2 [Baselines do Projeto](#312-baselines-do-projeto)
        * 3.1.3 [Estrutura do Repositório de Versões](#313-estrutura-do-repositório-de-versões)
    * 3.2 [Controle de Configuração e Mudança](#32-controle-de-configuração-e-mudança)
        * 3.2.1 [Processamento e Aprovação de Solicitações de Mudança](#321-processamento-e-aprovação-de-solicitações-de-mudança)
        * 3.2.2 [Comitê de Controle de Mudança (CCB)](#322-comitê-de-controle-de-mudança-ccb)
    * 3.3 [Estimativa do Status de Configuração](#33-estimativa-do-status-de-configuração)
        * 3.3.1 [Processo de Armazenamento de Mídia e Liberação do Projeto](#331-processo-de-armazenamento-de-mídia-e-liberação-do-projeto)
        * 3.3.2 [Relatórios e Auditorias](#332-relatórios-e-auditorias)
* 4. [Marcos](#4-marcos)
* 5. [Treinamento e Recursos](#5-treinamento-e-recursos)
* 6. [Controle de Software de Subcontratados e Fornecedores](#6-controle-de-software-de-subcontratados-e-fornecedores)


1. Introdução e Finalidade
--------------------------
O Plano de Gerenciamento de Configuração apresenta todas as tarefas do Gerenciamento de Configuração e mudanças que serão implementadas no decorrer do ciclo de vida do projeto DroidMetronome, produto do trabalho Integrador do 5° Período de Engenharia de Software - INF-UFG 2015/1 do grupo da empresa fictícia *DroidFoundry* (mais informações sobre os membros da equipe no [Plano de Projeto](../Plano de Projeto (Scrum)#88-equipe-responsabilidades-e-partes-interessadas)). 

Sua função contempla a identificação e configuração do software produzido, garantindo assim a sua integridade durante o desenvolvimento e o controle de mudanças durante o desenvolvimento do projeto, mantendo o domínio das mudanças ocorridas durante o desenvolvimento. Nesse documento detalha-se toda a infra-estrutura utilizada nesse projeto.

### 1.1 Definições, Acrônimos e Abreviações

|Termo   |Significado                                                                             |
|--------|----------------------------------------------------------------------------------------|
|Scrum   |Metodologia ágil para gestão e planejamento de projetos de software                     |
|RUP     |Rational Unified Process                                                                |
|IDE     |Ambiente de Desenvolvimento Integrado                                                   |
|GC      |Gerência de Configuração                                                                |
|CCM     |Comitê para o Controle de Mudanças                                                      |
|SM      |Solicitação de mudança                                                                  |
|Baseline|Conjunto de itens de configuração que conseguiram um estado comprovado de estabilidade. |

### 1.2 Referências

* [Template de Plano de Gerenciamento de Configuração](../TEMPLATE - Plano de Gerenciamento de Configuração), disponibilizado pelo professor da disciplina de Gerência de Configuração de Software para uso originalmente com o RUP;

* Especificação do Projeto Integrador do 5° Período de Engenharia de Software - INF-UFG 2015/1 disponibilizados pelos professores.

### 1.3 Visão Geral

A partir do tópico 2, teremos uma visão geral do passo a passo de como ocorrerá as etapas da confecção do produto.

- Seção 2 - Serão definidos os papéis, as responsabilidades das atividades e as ferramentas dentro do plano;

- Seção 3 - É exposto como serão identificados os Itens de Configuração, criadas e controladas as *baselines*, e a relação entre os Itens de Configuração e o repositório controlado com versões.

- Seção 4 - É apresentado os marcos internos e de cliente relacionados ao esforço de CM do projeto ou produto. É detalhado sobre o período em que o referido plano deve sofrer alterações;

- Seção 5 - Discorre sobre as ferramentas de software, a equipe e as capacitações necessárias para efetuar as ações necessárias de mudanças no produto necessárias;

- Seção 6 - Apresenta a forma de auditoria de configuração sobre *software* de terceiros.


2. Gerenciamento de Configuração de Software
--------------------------------------------
### 2.1 Organização, Responsabilidades e Interfaces

Gerente de Configuração (GC):
* [Gustavo Moraes dos Santos](mailto:gustavosotnas1@gmail.com) [**@gustavosotnas**](https://github.com/gustavosotnas)

A gerência de configuração faz um papel fundamental para que o desenvolvimento não seja prejudicado por informações inconsistentes, assim o gerente de configuração é responsável por controlar todas as mudanças e disponibilizar a todos os envolvidos as versões e os itens de configuração corretos e íntegros (artefatos de software) para que falhas do tipo não atrapalhem a evolução do desenvolvimento (auditoria das configurações).

#### Artefatos da Gerência de Configuração x Atividades da Gerência de Configuração

As atividades da Gerência de Configuração estão definidas no MPS.BR nível F e são divididas em GCOs, que serão abrangidos e controlados nos artefatos gerados. Como o Scrum não contempla soluções nesta área explicitamente, adaptações foram feitas para que a gerência de configuração fosse implementada no processo.

|                      Artefatos                       |       Atividades       |
|------------------------------------------------------|------------------------|
| Plano de Configuração                                | GCO1, GCO2             |
| Repositório organizado para os Itens de Configuração | GCO1, GCO2, GCO3, GCO5 |
| Baselines                                            | GCO3,                  |
| Banco de dados de Requisições de Mudança (Issues)    | GCO4, GCO5             |
| Relatórios de Auditorias da Configuração             | GCO5, GCO6, GCO7       |

### 2.2 Ferramentas, Ambiente e Infra-estrutura

|Tipo                                 |Ferramenta                                         |Versão     |
|-------------------------------------|---------------------------------------------------|-----------|
|Sistema Operacional                  |[Linux Mint](http://www.linuxmint.com)             |17.1       |
|Controle de Versão                   |[GIT](http://git-scm.com)                          |2.4.2      |
|Ambiente de Desenvolvimento (IDE)    |[Android Studio](https://developer.android.com/sdk)|141.1890965|
|Gerenciamento de Projetos            |[waffle.io](http://waffle.io)                      |           |
|Editor de Texto                      |[GitHub Wiki](http://github.com)                   |           |
|Editor de Diagramas                  |[draw.io](http://draw.io)                          |           |
|Editor de Imagens                    |[GIMP](http://www.gimp.org/)                       |2.8        |
|Editor de Desenho Vetorial           |[Inkscape](https://inkscape.org)                   |0.48.4     |
|Controle de mudanças                 |[GitHub Issues](http://github.com)                 |           |
|Comunicação                          |[Hangouts](http://plus.google.com/hangouts)        |           ||

3. O Programa de Gerenciamento de Configuração
----------------------------------------------
### 3.1 Identificação da Configuração

#### 3.1.1 Métodos de Identificação

Todos os artefatos gerados, com exceção de código fonte, neste projeto terão a seguinte nomenclatura:

`DroidMetronome_<TEXTO_LIVRE> - <TIPO_ART>.<EXT>`

|Identificador | Descrição
|--------------|------------|
|`**<TEXTO_LIVRE>**` (Não obrigatório) | Texto livre que identifique unicamente o arquivo. Ex.: Reunião 01.
|`**<TIPO_ART>**`   |Tipo do artefato. Ex: Ata, EAP, Diagrama de Caso de Uso, etc.
|`**<EXT>**`        |A extensão do arquivo. Ex.: doc, xls, java, etc.  

#### 3.1.2 Baselines do Projeto

Para que se dê a criação de uma baseline, é necessário que o gerente de configuração faça uma [Auditoria de Configuração](#332-relatórios-e-auditorias) primeiro e autorize a criação dessa *baseline*, haja vista que o mesmo estará envolvido em todas as etapas do projeto, sendo este responsável por preparar o ambiente em que os artefatos serão versionados.

##### Tag

As baselines, quando criadas, conterão todo o repositório Git, incluindo código fonte, diagramas, atas de reunião, etc. e serão numeradas com o seguinte formato, a partir do número 0 (zero):

`<major>.<minor>.<patch>`

E serão construídas com as seguintes orientações:

* Quebra de compatibilidade com versões anteriores, avança o `<major>`.
* Adição de novas funcionalidades sem quebrar compatibilidade com versões anteriores, avança o `<minor>`.
* Correção de bugs e outras alterações, avança `<patch>`.

Para mais informações, visite [http://semver.org/](http://semver.org/).

##### Notas de release

Ao criar uma nova baseline no [GitHub](http://github.com), há opção de colocar notas de release e anexar um arquivo executável do projeto em questão. No caso do **DroidMetronome**, um arquivo ***.apk*** construído a partir do código fonte do dado baseline pode ser o anexo, e as notas de release deverão ser feitas juntamente com a equipe de **Manutenção de Software** em texto na linguagem *Markdown* no seguinte esqueleto:

```
### Histórico de mudanças

- *[Novo: (...)]*
- *[Correção: (...)]*
- *[Melhoria: (...)]*
- *[Menor: (...)]*
```

A ordem das categorias de mudanças devem ser obedecidas conforme texto acima. Caso o **DroidMetronome** venha a ser hospedado na loja de aplicativos da Google, a [*Play Store*](https://play.google.com/store), as mesmas notas de release poderão ser usadas ao publicar novas atualizações do aplicativo.

#### 3.1.3 Estrutura do Repositório de Versões

O [GitHub](http://github.com) é uma plataforma de hospedagem de projetos de software que oferece, além de armazenamento de repositórios Git e SVN, uma área do repositório específica para documentação online (Portal Wiki) e outra para controlar tarefas e mudanças no projeto (issues). A fim de se ter melhor aproveitamento da plataforma e agilidade no ciclo de vida *Scrum* do **DroidMetronome**, todos os artefatos de software e o gerenciamento do projeto será feito no GitHub ou em ferramentas integradas ao GitHub. A decisão pela centralização do projeto nessa plataforma foi tomada pelo fato de que muitos projetos de software vistos e realizados pelos integrantes da equipe anteriormente tinham parte dos artefatos em uma plataforma, outra em outra plataforma, e os artefatos armazenados na plataforma menos usada dificilmente eram lidos ou revisados.

##### Repositório principal

O [repositório do **DroidMetronome**](https://github.com/gabrielaimeeg/DroidMetronome), podendo ser controlado pelo sistema de controle de versão [**GIT**](http://git-scm.com) ou **SVN**, deve ter os seguintes artefatos nos respectivos diretórios relacionados abaixo (em ordem alfabética):

|Diretório|Conteúdo                                                        |
|---------|----------------------------------------------------------------|
| **.** | • README do repositório
|***DroidMetronome*** | • Código fonte com *Javadoc* - projeto do ***Android Studio*** </br>
|***Gerência*** | *Diretório relacionado ao gerenciamento do projeto.*
|./reuniões | • Atas de reuniões em formato *Markdown* (.md)
|./waffle.io| • Screenshots do quadro de tarefas do projeto (*board*) da ferramenta de Gerenciamento de Projetos [waffle.io](http://waffle.io)
|***Processo*** | • Documento em PDF do Processo de Desenvolvimento de Software da empresa fictícia ***DroidFroundry*** </br> • Processo de Manutenção (***DroidFoundry***), excerto do PDS da ***DroidFoundry*** para uso apenas pelo [prof. Juliano](mailto:juliano@inf.ufg.br) </br> • Planilha de Avaliação MPS.BR (Scrum) ***DroidMetronome*** </br> • Referência para edição dos documentos de Processo no [Google Docs](http://docs.google.com) - README
|***Projeto*** | *Diretório relacionado à artefatos diversos do projeto.*
|./anexos | Arquivos de imagem de itens exportados do [draw.io](http://draw.io) e [Google Docs](http://docs.google.com) para uso no [Wiki](https://github.com/gabrielaimeeg/DroidMetronome/wiki): </br> • Diagrama de Caso de Uso do ***DroidMetronome***; </br> • Diagrama de Classes DroidMetronome; </br> • Diagrama de Componentes ***DroidMetronome***; </br> • Diagrama de Implantação ***DroidMetronome***; </br> • Estrutura Analítica do Projeto (EAP) do ***DroidMetronome*** </br> • Representação da Arquitetura - MVC; </br> • Tabela de Exposição de Riscos do Projeto ***DroidMetronome***; </br> • Referências das imagens dos diagramas - README
|./anexos/ciclo de vida | • Arquivos de imagem do Ciclo de Vida do projeto ***DroidMetronome***
|./anexos/registros de aprovação | • Arquivos de imagem com assinaturas à mão de integrantes da equipe ***DroidMetronome*** | 
|./extras | *Itens diversos relacionados ao projeto que não se encaixa em nenhuma das categorias montadas no repositório: Fotos, Vídeos, Apresentações, etc.*: </br> • Protótipo de Interface Gráfica (GUI) do aplicativo ***DroidMetronome***
|./extras/ícone | • Arquivos de imagem do ícone do projeto e aplicativo ***DroidMetronome*** | 


##### Repositório de documentação (Wiki)

O [Wiki do **DroidMetronome**](https://github.com/gabrielaimeeg/DroidMetronome/wiki), controlado apenas por [**GIT**](http://git-scm.com) e pelo GitHub de forma online, **não tem** divisão por diretórios, pelo fato de que este repositório tem apenas arquivos de texto na linguagem de marcação *Markdown* (.md) convertidos automaticamente para páginas HTML pelo GitHub para exibição online no navegador de Internet. Como o GitHub cria uma abstração de que é um *website* a documentação do repositório, não é exibido o formato de hierarquia de arquivos e pastas como no repositório principal.

Para estruturação do Wiki, a página principal ([Home](https://github.com/gabrielaimeeg/DroidMetronome/wiki)) e a [barra lateral do Wiki](https://github.com/gabrielaimeeg/DroidMetronome/wiki/_Sidebar) terão a divisão feita por "**Portais**", a exemplo dos [Portais do Wikipédia](http://pt.wikipedia.org/wiki/Portal:Índice), mas para áreas de conhecimento da Engenharia de Software aplicadas no projeto:

|Gerência de Projeto|Documentação relacionada ao gerenciamento do projeto|
|-------------------|----------------------------------------------------|
|Planejamento| • Plano de Projeto |
|Procedimentos| • Relatórios de Monitoramento |

|Gerência de Configuração|Documentação relacionada ao gerenciamento de itens de configuração do projeto|
|-------------------|----------------------------------------------------|
|Planejamento| • Plano de Gerência de Configuração |
|Procedimentos| • Relatórios de Auditorias de Configuração |

|Engenharia de Requisitos e Arquitetura|Documentação relacionada aos artefatos de elaboração do produto em alto nível |
|-------------------|----------------------------------------------------|
|Planejamento| • Documento de Especificação de Objetivos e Requisitos (EOR) </br> • Documento de Arquitetura de Software (DAS)|

|Verificação e Validação (V&V)|Documentação relacionada às atividades de V&V no projeto|
|-------------------|----------------------------------------------------|
|Planejamento| • Plano de Verificação e Validação |
|Procedimentos| • Documento de Procedimentos (para cada artefato escolhido no Plano para passar por V&V - exceto Planos Gerenciais) </br> • Relatório de Resultados (para cada artefato escolhido no Plano para passar por V&V - exceto Planos Gerenciais) |

|Manutenção|Documentação relacionada às atividades de Manutenção de software no projeto|
|-------------------|----------------------------------------------------|
|Planejamento| • Plano de Manutenção |

|Garantia da Qualidade |Documentação relacionada às atividades de Garantia da Qualidade no projeto|
|-------------------|----------------------------------------------------|
|Planejamento| • Plano de Garantia da Qualidade |
|Procedimentos| • Relação de não conformidades (para cada Plano Gerencial escolhido no Plano de GQA para passar por Avaliação) </br> • Relatório de Avaliação (para cada Plano Gerencial escolhido no Plano de GQA para passar por Avaliação) |

|Templates|Modelos de documentos diversos para uso em todo o repositório do projeto|
|-------------------|----------------------------------------------------|
|Gerência de Projeto| • Plano de Projeto </br> • Relatório de Monitoramento </br> • Agenda de Reunião </br> • Ata de Reunião |
|Gerência de Configuração | • Plano de Gerenciamento de Configuração </br> • Auditoria de Configuração |
|Engenharia de Requisitos e Arquitetura | • Documento de Arquitetura de Software </br> • Documento de Especificação de Objetivos e Requisitos (EOR) |
|Verificação e Validação (V&V) | • Plano de Verificação e Validação </br> • Documento de Procedimentos </br> • Relatório de Resultados |
|Manutenção| • Plano de Manutenção </br> • Documento de Solicitação de Mudança </br> • Documento de Análise de Viabilidade e Riscos </br> • Documento de Controle e Correção </br> • Notas de Release </br> • Documento de Migração |
|Garantia da Qualidade | • Plano de Garantia da Qualidade </br> • Relatório de avaliação </br> • Relação de não conformidades |

### 3.2 Controle de Configuração e Mudança

#### 3.2.1 Processamento e Aprovação de Solicitações de Mudança

O repositório é mantido e controlado em conjunto com os *Mantenedores* do software. A plataforma de ***Issues*** do GitHub é aonde serão feitas e registradas todas as atividades em relação à mudanças no software. As mesmas issues podem ser visualizadas na ferramenta de Gerenciamento de Projetos [waffle.io](http://waffle.io).

Quando alguém cria uma nova *issue* (reporta um *bug*, solicita uma nova funcionalidade), é feita uma análise de viabilidade e riscos. Se a mudança solicitada não é viável, é informada ao autor da solicitação a inviabilidade e é fechada a *issue*; caso contrário, os *Mantenedores* planejam e executam a mudança e o Gerente de Configuração e o de Verificação e Validação monitoram o procedimento. Caso a mudança feita tenha sido um sucesso (revisada), o gerente de configuração prepara mais uma *release* (*baseline*) do software.

#### 3.2.2 Comitê de Controle de Mudança (CCB)

O Comitê de Controle de Mudança (CCB) será responsável por avaliar o impacto, benefícios, riscos associados, além de aprovar e priorizar as mudanças submetidas para a reunião do CCB. É formada pelo Gerente de Configuração, o Mantenedor de Software e o Gerente de Projeto e que será responsável pela gestão de mudanças do projeto, para ter uma organização sobre as solicitações de mudanças no ***DroidMetronome***.

A gerente de projeto ficará responsável por redigir as Análises de Viabilidade e Riscos e o Planejamento de mudanças (caso sejam aprovadas), coordenar as reuniões, receber, organizar e comunicar informações referentes a mudanças e gerar a pauta, com antecedência de pelo menos um dia, e a ata com as decisões tomadas, disponibilizando-os em repositório único para manter um histórico de fácil acesso e consulta (item [3.1.3](#313-estrutura-do-repositório-de-versões)).

Um *Template* para *issue* de **Solicitação de Mudança (SM)** está disponível no [Wiki do GitHub](https://github.com/gabrielaimeeg/DroidMetronome/wiki) para padronizar as informações necessárias para uma solicitação de mudança.

O CCB deverá discutir sobre a elaboração de um cronograma de mudanças, onde serão colocadas as janelas de manutenção e os dias em que mudanças não são executadas.

O CCB deverá se reunir regularmente para avaliar as SM's, podendo ser semanalmente, ou 2x por semana.

A solicitação de mudança (SM) deve ser deve ser registrada nas ***Issues*** do GitHub, assim como as Análises de Viabilidade e Riscos e o Planejamento de mudanças, disponível no [repositório do projeto](https://github.com/gabrielaimeeg/DroidMetronome/issues). Algumas informações são necessárias para a devida criação do solicitação.

### 3.3 Estimativa do Status de Configuração

#### 3.3.1 Processo de Armazenamento de Mídia e Liberação do Projeto

O [repositório do projeto](https://github.com/gabrielaimeeg/DroidMetronome) deverá ser "clonado" por todos os integrantes da equipe de preferência em um diretório monitorado por um algum aplicativo de sincronização para nuvem (como [***Dropbox***](https://www.dropbox.com), [***MEGA***](https://mega.co.nz)) e caso algum imprevisto aconteça em algum computador de um integrante da equipe ou com o repositório, o conteúdo poderá ser recuperado pelo serviço de armazenamento em nuvem no qual estava o diretório do repositório Git.

O processo de liberação do projeto diz respeito ao conteúdo do **release**, a quem ele se destina e se há quaisquer problemas conhecidos e instruções de instalação. Mais informações no item [3.1.2](#312-baselines-do-projeto).

#### 3.3.2 Relatórios e Auditorias

As auditorias, que tem como entrada-chave a saída das atividades de Verificação e Validação de software, serão realizadas sempre antes da liberação da baseline para o cliente, sendo responsável por verificar se o que está sendo liberado para o cliente está completo, no que tange as cláusulas contratuais, e correta, atendendo ao requisitos estabelecidos.

A auditoria será responsável por verificar se os componentes estão presentes nas versões especificadas e confirmar a presença de todos os artefatos necessários. Caso, durante a auditoria, alguma falha seja encontrada devem ser executados os seguintes passos:

* Identificação do problema, apresentando a discrepância nos artefatos envolvidos.
* Identificar ação corretiva junto aos membros do CCB.
* Se for detectado a ausência de algum artefato, deve ser comunicado ao responsável do artefato para incluí-lo no gerenciamento de configuração.
* Se um requisito não for atendido plenamente, deve ser postergado para uma baseline futura ou negociar para cancelá-lo.
* Se uma *issue* (SM) estiver em aberto, deverá ser analisado qual o melhor encaminhamento, se deverá ser fechada, cancelada ou adiada.

Um *template* para documento de **Auditoria de Configuração (ACS)** está disponível no [Wiki do GitHub](https://github.com/gabrielaimeeg/DroidMetronome/wiki) para padronizar as informações necessárias para uma auditoria de configuração bem sucedida.

4. Marcos
---------
Os principais marcos do projeto são os de último dia de *sprint*, em que há a criação da *baseline* do repositório de controle de versão e a realização das cerimônias de final de *sprint* do *Scrum*. Mais informações no [Plano de Projeto](../Plano de Projeto (Scrum)#54-cronograma-e-marcos).

O Plano de Gerência de Configuração é alterado nos seguintes casos:
* O repositório de versões não está atendendo as necessidades dos integrantes da equipe;
* O Plano não foi aprovado pela ***V&V*** e precisa ser refatoração.

Quando for necessária a refatoração deste Plano, deve ser criada uma nova *issue* de solicitação de mudança no Plano de GCS.

5. Treinamento e Recursos
-------------------------
* No [README do repositório principal](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/README.md#quick-start) há um guia rápido para utilização do sistema de controle de versão [Git](http://git-scm.com);
* No site do GitHub há um tutorial iterativo para aprender a usar o [Git](http://git-scm.com) em 15 minutos, criado pelo ***Code School***: [https://try.github.io](https://try.github.io/)
* A documentação online do [Git](http://git-scm.com) tem diversos conteúdos a respeito de controle de versão e gerência de configuração de forma completa, mas didática: [http://git-scm.com/doc](http://git-scm.com/doc)
* Nos [guias online do GitHub](https://guides.github.com/) tem um guia rápido para aprendizagem da linguagem de marcação *Markdown*: [https://guides.github.com/features/mastering-markdown/](https://guides.github.com/features/mastering-markdown/)


6. Controle de Software de Subcontratados e Fornecedores
--------------------------------------------------------
Excepcionalmente no projeto de desenvolvimento do **DroidMetronome** não haverá Aquisição de software de terceiros, como especificado no [item 8.5 do Plano de Projeto](../Plano de Projeto (Scrum)#85-cronograma-custos-marcos-e-entregáveis).
