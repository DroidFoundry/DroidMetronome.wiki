DroidMetronome
=================================
<!--Os documentos Termo de Abertura e Documento de Visão foram resumidos neste único documento, visando eliminar a quantidade de documentação do Scrum-->

Índice Analítico
----------------

* 1. [Justificativas e Identificação do Projeto](#1-justificativas-e-identificação-do-projeto)
* 2. [Referências](#2-Referências)
* 3. [Escopo do Produto](#2-escopo-do-produto)
* 4. [Não-Escopo](#7-não-escopo)
* 5. [Escopo do Projeto](#8-escopo-do-projeto)
    * 5.1. [Monitoramento](#83-monitoramento)
    * 5.2. [Metodologia e Ciclo de Vida](#84-metodologia-e-ciclo-de-vida)
         * 5.2.1 [Metodologia](#421-metodologia)
         * 5.2.2 [Ciclo de Vida](#422-ciclo-de-vida)
    * 5.3. [Tarefas e Produtos de Trabalho](#43-tarefas-e-produtos-de-trabalho)
    * 5.4. [Cronograma e Marcos](#54-Cronograma-e-Marcos)	
    * 5.5 [Orçamento, Esforço e Custos](#55-Orçamento,-Esforço-e-Custos)
    * 5.6 [Análise e Priorização de Riscos](#56-Análise-e-Priorização-de-Riscos)
	* 5.7 [Necessidades, ambiente de trabalho, formas de coleta e armazenamento dos dados](#5-necessidades,-ambiente-de-trabalho,-formas-de-coleta-e-armazenamento-dos-dados)
* 6. [Planejamento da Comunicação](#6-planejamento-da-comunicação)
* 7. [Equipe, Responsabilidades e Partes Interessadas](#7-equipe-responsabilidades-e-partes-interessadas)

1. Justificativas e Identificação do Projeto
---------------------------------------------------------
Projeto de Software apresentado como trabalho para obtenção de aprovação na disciplina de Arquitetura de Software, Gerência de Configuração de Software, Gerência de Projeto de Software, Manutenção de Software, Qualidade de Software, e Verificação e Validação, no 5º período do semestre 2015/1 do curso de Engenharia de Software da Universidade Federal de Goiás. O projeto possui objetivo acadêmico e de aprendizado. Sua realização acarretará experiência e crescimento acadêmico e pessoal para os envolvidos.

Um projeto pequeno, porém completo, foi a estratégia utilizada na escolha do software, pois cumpre com os objetivos e é viável em um período semestral. O desafio de desenvolver o DroidMetronome® não está na implementação de suas funcionalidades, uma vez que o desafio de desenvolver um aplicativo de metrônomo para dispositivos móveis não é muito grande e que também já existem vários aplicativos que realizam a mesma tarefa. O desafio está no atendimento aos seus atributos de qualidade.

2. Referências
--------------
- [PDS (Processo de Desenvolvimento de Software)]()
- [Plano de Gerência de Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o)
- [Issue de Solicitação de Mudança do Plano](https://github.com/gabrielaimeeg/DroidMetronome/issues/37)
- [Relatório de Monitoramento- Sprint 1](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Monitoramento)
- [Relatório de Monitoramento 1 - Sprint 2](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Monitoramento%202)
- [Relatório de Monitoramento 2 - Sprint 2](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Monitoramento%203)

3. Escopo do Produto
---------------------

Um metrônomo é um relógio que mede o tempo andamento musical produzindo pulsos de duração regular, ele pode ser utilizado para fins de estudo ou interpretação musical. O projeto visa a produção de um metrônomo eletrônico em formato de aplicativo para celulares Android, cujo objetivo é facilitar todas as necessidades dos seus usuários em questão de compasso e ritmo musical.

Deverá ser possível definir tipos diferentes de compassos, definir velocidade dos compassos, escolha de figuras rítmicas, escolha de um tipo de som para reprodução, definição de timer para reprodução contínua, habilitar ou desabilitar opções de LED e de vibração, definir modo auto-lock e deverá fazer integração com redes sociais.

Um metrônomo, de forma geral, pode ser utilizado tanto por músicos profissionais, quanto por iniciantes nos estudos musicais. Fonoaudiólogos e musicoterapeutas também fazem parte do público beneficiado pela criação de metrônomos elétricos.

Embora já existam produtos com a mesma proposta no mercado, o DroidMetronome® visa prover qualidade a quem optar por este aplicativo, além de cumprir com o objetivo acadêmico principal.

![Casos de Uso](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronomeANTIGO/2264e459ec4b0b256276999b85627b3418e17161/diagramas/Diagrama%20de%20caso%20de%20uso%20UML%20DroidMetronome%202.0.png)

4. Não-Escopo
-----------------------------
Não pertence ao escopo deste produto a criação de plataformas físicas alternativas para o metrônomo, a criação de ritmos ou sons alternativos para o metrônomo e conexão com a Internet no aplicativo.

5. Escopo do Projeto
-----------------------------

### 5.1 Monitoramento

Com o objetivo de acompanhar andamento do projeto será realizado um relatório de monitoramento, contemplando e relatando o andamento do cronograma, riscos, marcos, comunicações, desvios de custo e esforço, andamento das atividades e problemas relatados pelas partes durante o andamento do projeto.

###5.2 Metodologia e Ciclo de Vida

####5.2.1 Metodologia

Para este projeto foi definido que a metodologia utilizada será o Scrum. No Scrum, o projeto será divido em duas Sprints( uma iteração dentro do qual um conjunto de atividades deve ser executado), já que se trata de uma metodologia iterativa e incremental. As funcionalidades a serem implementadas serão mantidas em uma lista (Product Backlog), que será selecionada na Sprint Planning 1.

Uma reunião de planejamento deve ser feita, na qual o Product Owner prioriza os itens do Product Backlog e a equipe seleciona as atividades que ela será capaz de implementar durante o Sprint que se inicia, chamada de Sprint Planning 2, e ocorrerá logo após a seleção das histórias de usuário da sprint. As tarefas alocadas em um Sprint serão transferidas do Product Backlog para o Sprint Backlog.

Ao final de um Sprint, a equipe apresenta as funcionalidades implementadas em uma Sprint Review Meeting. Finalmente, faz-se uma Sprint Retrospective e a equipe parte para o planejamento do próximo Sprint.

####5.2.2 Ciclo de Vida

Para o ciclo de vida foram criadas as seguintes fases:

Fase de Planejamento, com a sub-fase:

- Concepção

Fase de Iterações(Sprints), com as sub-fases:

- Elaboração
- Construção

Fase de Encerramento do Projeto, com a sub-fase:

- Transição

A fase de Planejamento (Concepção) marca o início do projeto de desenvolvimento, com o estabelecimento do escopo do produto a ser desenvolvido/estabelecimento da visão de produto, análise e discussão de viabilidade e definição/aprovação do Plano de projeto. Nessa fase não há incrementos ou iterações, já que seu papel durante as iterações será de monitoração/controle, estando presente durante todo o projeto, a menos que mudanças sejam necessárias no planejamento ao decorrer da sprint, neste caso, a manutenção deverá ser acionada para a refatoração do que foi definido na fase de planejamento.

Já a fase de Elaboração é onde são feitas as Sprint Planning 1 e 2, toda a Engenharia de Requisitos e se projeta a arquitetura do software; esta etapa marca o início da sprint. É a partir dessa fase começam as iterações, deverão ser definidas as metas a serem cumpridas no final de cada um destes. O marco do fim dessa sub-fase é ter a Arquitetura de Software validada/revisada, com um documento de requisitos produzido e aprovado.

No ciclos de Construção há o desenvolvimento propriamente dito do sistema, em termos de códigos-fonte. Com base nas informações obtidas anteriormente em todos os documentos, toda a equipe vai trabalhar para gerar um componente de software versionado, testado e validado no final de cada Sprint. O marco do fim dessa sub-fase é a versão Operacional do Sistema, a documentação de usuário (Release e Notes) completa, a Versão do Sistema testada e o Pacote de Distribuição operacional do software.

Já na fase de Encerramento do Projeto temos a Transição, sub-fase em que há a adequação do sistema ambiente final, tendo como marco final as reuniões de revisão e restrospectiva da sprint, com o Pacote de Distribuição final do software implantado.

### 5.3 Tarefas e Produtos de Trabalho

![EAP](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronomeANTIGO/afddaceb45dc0652537ca59e78eff51c1b7ae607/diagramas/EAP%20DroidMetronome%202.0.png)

A estrutura analítica acima visa esclarecer quais serão os entregáveis do projeto. Como mostrado na legenda, os artefatos em branco são elaborados na fase de planejamento e só serão modificados, gerando uma nova versão, caso necessário. Tal necessidade é avaliada no relatório de monitoramento. Os artefatos em amarelo claro serão gerados uma vez para cada uma das sprints, ou seja, mais de uma vez durante o projeto. Por último, os cinzas se referem aos casos de uso implementados na primeira sprint e o segundo aos implementados na segunda sprint.

Sendo assim, a seguinte tabela identifica os arteftos que deverão ser entregues ao final de cada sprint, fora os artefatos de planejamento(representados em branco na EAP).

Etapa do Projeto | Entregáveis
------|------------
Sprint 1 | CSU1, CSU2, CSU3, CSU4, CS5, EAP1.2, EAP3.2, EAP5.2, EAP6.2, EAP6.3, EAP7.2, EAP7.3, EAP7.4, EAP7.5, EAP7.6, EAP7.7, EAP7.8 e EAP7.9
Sprint 2 | CSU6, CSU7, CSU8, CSU9, EAP1.2, EAP2.2, EAP3.2, EAP5.2, EAP6.2, EAP6.2, EAP6.3, EAP7.2, EAP7.3, EAP7.4, EAP7.5, EAP7.6, EAP7.7, EAP7.8, EAP7.9, EAP7.10, EAP7.11, EAP7.12, EAP7.13, EAP7.14, EAP7.15, EAP7.16 e EAP8.5

* Os artefatos EAP2.2, EAP6.2, EAP7.10, EAP7.11, EAP7.12, EAP7.13, EAP7.14, EAP7.15, EAP7.16 e EAP8.5 não puderam ser gerados na primeira sprint, por motivos citados no Relatório de Monitoramento 1; logo, serão gerados apenas na segunda sprint.

###5.4 Cronograma e Marcos

O tempo determinado para a execução do projeto foi pré-definido pela Prof. Adriana, de forma que esta primeira etapa terá duração máxima de 30 dias, a partir do dia 04/05, sendo que o tempo máximo de duração de cada sprint será de duas semanas. Sendo assim, dia 18/05 deveria o término do primeiro sprint e o início do segundo sprint. Entretanto, o término real do primeiro sprint ocorreu no dia 26 de Maio, deixando apenas uma semana para a segunda sprint, o que acarretará em maior esforço para a equipe, que necessitará de mais tempo dedicado ao projeto do que na sprint anterior. Portanto, o início da segunda sprint será no dia 26/05 e finalizará no dia 01/06.

Artefato | Data Prevista para entrega
----------|-------------------------
Sprint Planning 1 | 25/05
Sprint Planning 2 | 25/05
Documento de Elicitação de Objetivos e Requisitos | 26/05
V&V no EOR | 26/05
Documento de Arquitetura | 27/05
V&V no DAS | 27/05
V&V no Diagrama de Classes | 27/05
V&V no Diagrama de Componentes | 27/05
Casos de Teste | 28/05
Codigo-Fonte | 29/05
Javadoc | 29/05
Relatóirios de Testes | 29/05 e 30/05
Relatórios de Qualidade | 30/05
Reunião de Revisão | 31/05
Reunião de Retrospectiva | 31/05
Baseline | 01/06

Os Marcos do projeto serão feitos no último dia da sprint, em que haverá a reunião de retrospectiva da sprint e a baseline será criada.


###5.5 Orçamento, Esforço e Custos

Devido ao objetivo estritamente acadêmico do projeto e o uso apenas de ferramentas livres, o orçamento final do projeto serão nulo, ou seja, não haverá custo financeiro para o desenvolvimento do mesmo. O esforço será determinado atribuindo-se o valor 1 para cada caso de uso e somando os valores daqueles casos de uso necessários para a implementação. O detalhamento do método de levantamento de esforço em horas para cada caso de uso será melhor explicado na ata da reunião da Sprint Planning 2(Planning Poker); quando as histórias de usuário da estiverem sido selecionadas e separadas em atividades.

###5.6 Análise e Priorização de Riscos

Os riscos aqui tratados visam antecipar acontecimentos que podem prejudicar o cumprimento das exigências deste Plano de Projeto; ou seja, riscos específicos de qualidade do produto serão tratados com mais precisão na durante a Verificação e Validação do período de desenvolvimento.

O método utilizado para o levantamento dos riscos foi um check-list tanto de possíveis riscos, quanto de experiência de projetos anteriores. As categorias utilizadas para separar os riscos foram: Riscos Técnicos de Qualidade/Desempenho, Riscos de Gerência de Projeto, Riscos Organizacionais, Riscos Externos. A estratégia básica de reação ao risco foi analisada e definida para cada risco na tabela abaixo:

#### Check-list

1. Cronograma Apertado
2. Programadores iniciantes terem problemas com Android
3. Falta de Rede
4. Não Comparecimento em Reuniões
5. Doença
6. Atividades em Paralelo

#### Tabela de Riscos

Risco | Categoria | Probabilidade | Impacto | Estratégia de Reação
---------|--------|---------------|---------|----------------------------------------------------
Cronograma Apertado | Risco de Gerência de Projetos | 5 | 4 | Passivo: o Plano de Projeto será refatorado caso este risco ocorra
Programadores iniciantes terem problemas com Android | Riscos Técnicos de Qualidade e Desempenho | 3 | 5 | Mitigação: equipe estudou e continuará estudando a linguagem até o final do projeto
Falta de Rede | Riscos Externos | 2 | 3 | Evitar: a equipe não conseguirá prever este risco e realizara adaptações momentâneas
Não Comparecimento em Reuniões | Riscos Organizacionais | 1 | 2 | Evitar:  equipe não conseguirá prever este risco e realizara adaptações momentâneas
Doença | Riscos Externos | 1 | 2 | Evitar: equipe não conseguirá prever este risco e realizara adaptações momentâneas
Atividades em Paralelo | Questões Organizacionais | 4 | 4 | Passivo: caso haja sobrecarga dos envolvidos, o Plano de Projeto deverá ser refatorado

|Legenda|
|------------------
|**ACEITAR RISCO**: o risco não será mitigado. <br/>_Passivo_ – nada pode ser feito até que o risco ocorra.<br/> _Ativo_ – fazer um plano de contingência.<br/>|
|**TRANSFERIR RISCO**: o risco será assumido por pessoa ou equipe externa.<br/>|
|**MITIGAR RISCO**: reduzir a probabilidade e/ou consequências de um evento.<br/>|
|**ELIMINAR/EVITAR**: risco de alta exposição e não há como mitigar.<br/> |

Para concluirmos quais riscos deverão receber maiores cuidados, analisemos a seguinte tabela, que calcula a exposição do risco, multiplicando seu impacto pela sua probabilidade.

#### Tabela de Exposição

**Exposição** = Probabilidade x Impacto
![Tabela de Exposição DroidMetronome](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Tabela%20de%20Exposi%C3%A7%C3%A3o%20de%20Riscos.png)

##### Legenda

Número | Prioridade
|------|--------|
|1 | Muito Baixo |
|2 | Baixo|
|3 | Médio|
|4 | Alto|
|5 | Muito Alto|

Com base na tabela acima, concluímos que os riscos que devem ter mais atenção são aqueles em vermelho, possuindo exposição 15, 16, 20 ou 25. Os amarelos possuem exposição média e os verdes, exposição pequena. Ou seja, os riscos Cronograma Apertado, Programadores Iniciantes e Atividades em Paralelo deverão receber atenção durante o projeto. A Tabela de Riscos encontra-se ordenada na forma decrescente de prioridade de tratamento dos riscos.

###5.7 Necessidades, Ambiente de trabalho, formas de coleta e armazenamento dos dados

Devido à escassa quantidade de tempo para a equipe se reunir, foi decidido que o tempo de encontro semanal será destinado a reuniões para resolver assuntos relevantes. Portanto, boa parte da implementação e execução do projeto será realizado em computadores pessoais dos envolvidos, utilizando plataformas open sourse e compartilhados utilizando sistemas de controle de versão para o gerenciamento do projeto.

Outra necessidade observada foi de utilizar sistemas operacionais de núcleo Linux para a melhor performance da ferramenta Android SDK. Optou-se pelo uso do LinuxMint, que foi instalado no computador pessoal de todos os integrantes da equipe, juntamente com o Android SDK. Para o armazenamento, coleta  distribuição dos dados foi escolhido o Git como ferramenta de Gerência de Configuração. Mais informações no [Plano de Gerenciamento da Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o).

6. Planejamento da Comunicação
-------------------------------	

Qualquer tipo de comunicação entre os integrantes do projeto deverá ser formalizada no GitHub. Atas e agendas de reuniões deverão seguir formato indicado no Plano de Gerência de Configuração. As reuniões semanais devem ser marcadas pelo Gerente de Projetos, porém, reuniões emergenciais podem ser acionadas por qualquer integrante da equipe com pessoas relevantes para resolver o problema.

Todos os integrantes terão acesso livre a qualquer registro gerado durante o projeto, podendo criar e modificar os registro das comunicações, afim de esclarecer o que foi decidido; porém, tais alterações devem ser feitas no GitHub a fim de serem recuperadas, caso necessário. Mais informações no [Plano de Gerência de Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o).

As principais comunicações de cada área do projeto está descrita na sessão Comunicações do [PDS(Processo de Desenvolvimento de Projeto)]().

7. Equipe, Responsáveis, Competências e Viabilidade
---------------------------------------------------

           Nome             |            Papel           | Responsável por | Competências
-----------------------------|----------------------------|--------------|---------
Gabriela Aimée Guimarães    | Gerente de Projetos        | *Product Owner*  | [LinkedIn de Gabriela](https://www.linkedin.com/profile/view?id=413123964&authType=NAME_SEARCH&authToken=a90f&locale=pt_BR&trk=tyah&trkInfo=clickedVertical%3Amynetwork%2Cidx%3A1-1-1%2CtarId%3A1432785516395%2Ctas%3Agabriela%20)
Gustavo Moraes dos Santos   | Gerente de Configuração    | *Scrum Master*   | [LinkedIn de Gustavo](https://www.linkedin.com/profile/view?id=425754093&authType=name&authToken=Bnkr&trk=hp-feed-member-photo)
Hiago Augusto Koziel Rahmig | Gerente de Requisitos      | *Scrum Team*     | [LinkedIn de Hiago](https://www.linkedin.com/profile/view?id=420823811&authType=NAME_SEARCH&authToken=0V1R&locale=pt_BR&trk=tyah&trkInfo=clickedVertical%3Amynetwork%2Cidx%3A1-1-1%2CtarId%3A1432789904666%2Ctas%3Ahiag)
Paulo de Oliveira Neto      | Desenvolvedor e Mantenedor | *Scrum Team*     | [LinkedIn de Paulo](https://www.linkedin.com/profile/view?id=362798728&authType=NAME_SEARCH&authToken=jDYZ&locale=pt_BR&trk=tyah&trkInfo=clickedVertical%3Amynetwork%2Cidx%3A1-1-1%2CtarId%3A1433794351174%2Ctas%3Apaulo+neto)
Pedro Henrique Silva Farias | Desenvolvedor e Mantenedor | *Scrum Team*     | [LinkedIn de Pedro](https://www.linkedin.com/profile/view?id=377789446&authType=NAME_SEARCH&authToken=OpRk&locale=pt_BR&trk=tyah&trkInfo=clickedVertical%3Amynetwork%2Cidx%3A1-1-1%2CtarId%3A1432785359675%2Ctas%3Apedro)
Renan Ofugi Mikami          | Gerente de Testes          | *Scrum Team*     | [LinkedIn de Renan](https://www.linkedin.com/profile/view?id=273701283&authType=NAME_SEARCH&authToken=IOSN&locale=pt_BR&trk=tyah&trkInfo=clickedVertical%3Amynetwork%2Cidx%3A1-1-1%2CtarId%3A1432785303454%2Ctas%3Aren)
Julliany Alves da Silva     | Arquiteta de Software      | *Scrum Team*     | [LinkedIn de Julliany](https://www.linkedin.com/profile/view?id=282441747&authType=NAME_SEARCH&authToken=oYXM&locale=pt_BR&trk=tyah&trkInfo=clickedVertical%3Amynetwork%2Cidx%3A1-1-1%2CtarId%3A1432785285907%2Ctas%3Ajuliann)

Partindo desdes fatores apresentados durante o plano e com a aprovação dos professores, o Projeto foi considerado viável; pois apresenta prazos e metas coerentes com a capacidade dos integrantes e sua aprovação foi realizada e registrada na pasta de Registros de Aprovação.

Aprovação do Plano de Projeto
-----------------------------
![termo de aprovação plano GPR](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/registros%20de%20aprova%C3%A7%C3%A3o/DroidMetronome_%20Aprova%C3%A7%C3%A3o%20do%20EOR%20%28Sprint%202%29.jpg)