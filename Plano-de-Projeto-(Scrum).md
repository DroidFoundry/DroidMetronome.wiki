DroidMetronome
=================================
<!--Os documentos Termo de Abertura e Documento de Visão foram resumidos neste único documento, visando eliminar a quantidade de documentação do Scrum-->

Índice Analítico
----------------

* 1. [Justificativas e Identificação do Projeto](#1-justificativas-e-identificação-do-projeto)
* 2. [Referências](#2-referências)
* 3. [Escopo do Produto](#3-escopo-do-produto)
* 4. [Não-Escopo](#4-não-escopo)
* 5. [Escopo do Projeto](#5-escopo-do-projeto)
    * 5.1. [Monitoramento](#51-monitoramento)
    * 5.2. [Metodologia e Ciclo de Vida](#52-metodologia-e-ciclo-de-vida)
         * 5.2.1 [Metodologia](#521-metodologia)
         * 5.2.2 [Ciclo de Vida](#522-ciclo-de-vida)
    * 5.3. [Tarefas e Produtos de Trabalho](#53-tarefas-e-produtos-de-trabalho)
    * 5.4. [Cronograma e Marcos](#54-cronograma-e-marcos)	
    * 5.5 [Orçamento, Esforço e Custos](#55-orçamento,-esforço-e-custos)
    * 5.6 [Análise e Priorização de Riscos](#56-análise-e-priorização-de-riscos)
    * 5.7 [Necessidades, ambiente de trabalho, formas de coleta e armazenamento dos dados](#5-Necessidades,-ambiente-de-trabalho,-formas-de-coleta-e-armazenamento-dos-dados)
* 6. [Planejamento da Comunicação](#6-Planejamento-da-Comunicação)
* 7. [Equipe, Responsabilidades e Partes Interessadas](#7-Equipe,-Responsabilidades-e-Partes-Interessadas)
* 8. [Aprovação do Plano de Projeto](#8-Aprovação-do-Plano-de-Projeto)

1. Justificativas e Identificação do Projeto
---------------------------------------------------------
Projeto de Software apresentado como trabalho para obtenção de aprovação na disciplina de Arquitetura de Software, Gerência de Configuração de Software, Gerência de Projeto de Software, Manutenção de Software, Qualidade de Software, e Verificação e Validação, no 5º período do semestre 2015/1 do curso de Engenharia de Software da Universidade Federal de Goiás. O projeto possui objetivo acadêmico e de aprendizado. Sua realização acarretará experiência e crescimento acadêmico e pessoal para os envolvidos.

Um projeto pequeno, porém completo, foi a estratégia utilizada na escolha do software, pois cumpre com os objetivos e é viável em um período semestral. O desafio de desenvolver o DroidMetronome® não está na implementação de suas funcionalidades, uma vez que o desafio de desenvolver um aplicativo de metrônomo para dispositivos móveis não é muito grande e que também já existem vários aplicativos que realizam a mesma tarefa. O desafio está no atendimento aos seus atributos de qualidade.

2. Referências
--------------
- [PDS (Processo de Desenvolvimento de Software)](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Processo/PDS%20-%20DroidFoundry%20%26%207-Beats%20SoundWare.pdf)
- [Plano de Gerência de Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o)
- [Issue de Solicitação de Mudança do Plano](https://github.com/gabrielaimeeg/DroidMetronome/issues/37)
- [Relatório de Monitoramento 1(Sprint 1)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Monitoramento)
- [Relatório de Monitoramento 2(Sprint 2)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Monitoramento%202)
- [Relatório de Monitoramento 3(Sprint 2)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Monitoramento%203)
- [Relatório de Monitoramento 4(Sprint 3)](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Relat%C3%B3rio%20de%20Monitoramento%204)

3. Escopo do Produto
---------------------

Um metrônomo é um relógio que mede o tempo andamento musical produzindo pulsos de duração regular, ele pode ser utilizado para fins de estudo ou interpretação musical. O projeto visa a produção de um metrônomo eletrônico em formato de aplicativo para celulares Android, cujo objetivo é facilitar todas as necessidades dos seus usuários em questão de compasso e ritmo musical.

Deverá ser possível definir tipos diferentes de compassos, definir velocidade dos compassos, escolha de figuras rítmicas, escolha de um tipo de som para reprodução, definição de timer para reprodução contínua, habilitar ou desabilitar opções de LED e de vibração, definir modo auto-lock e deverá fazer integração com redes sociais.

Um metrônomo, de forma geral, pode ser utilizado tanto por músicos profissionais, quanto por iniciantes nos estudos musicais. Fonoaudiólogos e musicoterapeutas também fazem parte do público beneficiado pela criação de metrônomos elétricos.

Embora já existam produtos com a mesma proposta no mercado, o DroidMetronome® visa prover qualidade a quem optar por este aplicativo, além de cumprir com o objetivo acadêmico principal.

![Casos de Uso](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/DroidMetronome_Diagrama%20de%20caso%20de%20uso.png)

4. Não-Escopo
-----------------------------
Não pertence ao escopo deste produto a criação de plataformas físicas alternativas para o metrônomo, a criação de ritmos ou sons alternativos para o metrônomo e conexão com a Internet no aplicativo.

5. Escopo do Projeto
-----------------------------

### 5.1 Monitoramento

Com o objetivo de acompanhar o andamento do projeto, serão elaborados Relatórios de Monitoramento, contemplando e relatando o andamento do cronograma, riscos, marcos, comunicações, desvios de custo e esforço, andamento das atividades e problemas relatados pelas partes durante o desenvolvimento do projeto.

###5.2 Metodologia e Ciclo de Vida

####5.2.1 Metodologia

A metodologia utilizada para o desenvolvimento será o Scrum. Neste, o projeto será divido em 3 (três) Sprints (uma iteração dentro do qual um conjunto de atividades deve ser executado), já que se trata de uma metodologia iterativa e incremental. As funcionalidades a serem implementadas serão selecionadas e mantidas em uma lista denominada Product Backlog.

Uma reunião de planejamento deve ser feita, na qual o Product Owner prioriza os itens do Product Backlog e a equipe seleciona as atividades que ela será capaz de implementar durante o Sprint que se inicia, chamada de Sprint Planning e ocorrerá logo após a seleção das histórias de usuário da sprint. As tarefas alocadas em um Sprint serão transferidas do Product Backlog para o Sprint Backlog.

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

A fase de Planejamento (Concepção) marca o início do desenvolvimento, com o estabelecimento do escopo do produto a ser desenvolvido, análise e discussão de viabilidade e aprovação do Plano de projeto. Nessa fase não há incrementos ou iterações, já que seu papel durante as iterações será o de monitoramento, passando por todo o projeto. Se houver necessidade de mudanças no planejamento ao decorrer das sprints, a manutenção deverá ser acionada para a retificação do que foi planejado.

Já na fase de Elaboração, são feitas as Sprint Planning 1, 2 e 3, a Engenharia de Requisitos e projeta-se a arquitetura do software. Esta etapa marca o início da sprint e é a partir dessa fase que começam as iterações, onde deverão ser definidas as metas a serem cumpridas no final de cada um. O marco do fim dessa sub-fase é ter a Arquitetura de Software validada e revisada, com um documento de requisitos produzido e aprovado.

Nos ciclos de Construção, ocorre o desenvolvimento do sistema, em termos de códigos-fonte. Com base nas informações mensuradas nos documentos, toda a equipe se esforça para gerar um componente de software versionado, testado e validado no final de cada Sprint. O marco do fim desta sub-fase se compõe da versão Operacional do Sistema, da documentação de usuário (Release e Notes) completa, da Versão do Sistema testada e do Pacote de Distribuição operacional do software.

Já na fase de Encerramento do Projeto temos a Transição, sub-fase em que há a adequação do sistema no ambiente final, tendo como marco final as reuniões de revisão e retrospectiva da sprint, com o Pacote de Distribuição final do software implantado.

### 5.3 Tarefas e Produtos de Trabalho

![EAP](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Projeto/anexos/DroidMetronome_Estrutura%20anal%C3%ADtica%20do%20projeto%20-%20EAP.png)

A estrutura analítica acima visa esclarecer quais serão os entregáveis do projeto. Como mostrado na legenda, os artefatos em branco são elaborados na fase de planejamento e só serão modificados, gerando uma nova versão, caso necessário. Tal necessidade é avaliada no relatório de monitoramento. Os artefatos em amarelo claro serão gerados uma vez para cada uma das sprints, ou seja, mais de uma vez durante o projeto. Os cinzas se referem aos casos de uso implementados na primeira sprint e o segundo aos implementados na segunda sprint. Por último, os artefatos em vermelho serão gerados na 3ª Sprint.

Sendo assim, a seguinte tabela identifica os arteftos que deverão ser entregues ao final de cada sprint, fora os artefatos de planejamento(representados em branco na EAP).

Etapa do Projeto | Entregáveis
------|------------
Sprint 1 | CSU1, CSU2, CSU3, CSU4, CS5, EAP1.2, EAP3.2, EAP5.2, EAP6.2, EAP6.3, EAP7.2, EAP7.3, EAP7.4, EAP7.5, EAP7.6, EAP7.7, EAP7.8 e EAP7.9
Sprint 2 | CSU6, CSU8, CSU9, EAP1.2, EAP2.2, EAP3.2, EAP5.2, EAP6.2, EAP6.2, EAP6.3, EAP7.2, EAP7.3, EAP7.4, EAP7.5, EAP7.6, EAP7.7, EAP7.8, EAP7.9, EAP7.10, EAP7.11, EAP7.12, EAP7.13, EAP7.14, EAP7.15, EAP7.16 e EAP8.5
Sprint 3 | CSU7, CSU10, CSU11, EAP1.2, EAP2.2, EAP3.2, EAP5.2, EAP6.3, EAP6.4, EAP6.5, EAP7.2, EAP7.3, EAP7.4, EAP7.5, EAP7.6, EAP7.7, EAP7.8, EAP7.9, EAP7.10, EAP7.11, EAP7.12, EAP7.13, EAP7.14, EAP7.15, EAP7.16 e EAP8.5

###5.4 Cronograma e Marcos

O tempo determinado para a execução do projeto foi preestabelecido pela Profª Adriana e levando-se em consideração as particularidades do Projeto e da equipe, conforme segue:
- O primeiro Sprint inicia-se no dia 04/05 e termina no dia 15/05;
- O segundo Sprint inicia-se no dia 16/05 e termina no dia 01/06;
- O terceiro Sprint inicia-se no dia 04/06 e termina no dia 15/06;

A estimativa de esforço das etapas de planejamento, elaboração e transição da terceira sprint foi baseada na experiência adquirida pela equipe durante a realização das Sprints 1 e 2. Já o método de estimativa da etapa de construção foi feito através da análise de pontos de função dos casos de uso e está definido na [Ata de Reunião](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Ger%C3%AAncia/reuni%C3%B5es/DroidMetronome_Reuni%C3%A3o%2012%20(Sprint%20Planning%202%20Sprint%203)%20-%20Ata.md) da Sprint Planning 2. 
As horas totais foram divididas da seguinte forma:
* 35 horas dedicadas para Planejamento(25% das horas totais);
* 41 horas dedicadas para Elaboração(28% das horas totais);
* 54 horas dedicadas para Construção(37% das horas totais);
* 13 horas dedicadas para Transição(10% das horas totais);

Totalizando 143 horas dedicadas ao projeto.

Etapa | Artefato | Estimativa de Esforço | Data Prevista para entrega
------|----------|----------|---------------
Planejamento | Issue de adição do novo membro | 2 | 04/06
Planejamento | Refatoração do Plano de Projeto | 5 | 05/06
Planejamento | Refatoração do Plano de Gerência da Configuração | 5 | 06/06
Planejamento | Refatorar Plano de V&V | 5 | 06/06
Planejamento | Refatoração do Plano de Qualidade | 5 | 07/06
Planejamento | Análise de Impacto da Manutenção | 13 | 07/06
Elaboração | V&V no CSU7 | 5 | 08/06
Elaboração | V&V no CSU10 | 8 | 08/06
Elaboração | V&V no CSU11 | 8 | 08/06
Elaboração | Refatoração do EOR | 5 | 09/06
Elaboração | V&V no EOR | 3 | 09/06
Elaboração | Incremento no diagrama de Componentes e no de Classe | 3 | 09/06
Elaboração | V&V no Diagrama de Classes | 3 | 10/06
Elaboração | V&V no Diagrama de Componentes | 3 | 10/06
Elaboração | V&V no DAS | 3 | 10/06
Construção | Definir Modo Vibratório (CSU10) | 5 | 10/06
Construção | Definir Modo LED (CSU11) | 8 | 11/06
Construção | Escolher Figura Rítmica (CSU7) | 3 | 11/06
Construção | Fazer Javadoc do Código | 8 | 11/06
Construção | Garantia de Qualidade na Gerência de Projeto | 5 | 12/06
Construção | Garantia da Qualidade em Gerência de Requisitos | 5 | 12/06
Construção | Garantia de Qualidade em V&V | 5 | 12/06
Construção | Garantia da Qualidade em Gerência e Configuração | 5 | 12/06
Construção | Garantia da Qualidade em Manutenção | 5 | 13/06
Construção | Realizar Teste de Sistema | 5 | 13/06
Transição | Reunião do Marco de Projeto | 2 | 14/06
Transição | Reunião de Revisão e Retrospectiva | 2 | 14/06
Transição | Auditoria de Configuração 3 | 8 | 14/06
Transição | Baseline da Sprint 3 | 1 | 15/06

Os Marcos do projeto serão feitos no último dia da sprint, em que haverá a reunião de retrospectiva da sprint e a baseline será criada.

###5.5 Orçamento, Esforço e Custos

Devido ao objetivo estritamente acadêmico do projeto e o uso apenas de ferramentas livres, o orçamento final do projeto será nulo, isto é, não haverá custo financeiro para o desenvolvimento do mesmo. O esforço será determinado atribuindo-se o valor 1 para cada caso de uso e somando os valores daqueles casos de uso necessários para a implementação. O detalhamento do método de levantamento de esforço em horas para cada caso de uso será melhor explicado na ata da reunião da Sprint Planning 2(Planning Poker), quando as histórias de usuário da estiverem sido selecionadas e separadas em atividades.

###5.6 Análise e Priorização de Riscos

Os riscos aqui tratados visam antecipar acontecimentos que podem prejudicar o cumprimento das exigências deste Plano de Projeto, ou seja, riscos específicos de qualidade do produto serão tratados com mais precisão durante a Verificação e Validação do período de desenvolvimento.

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
Atividades em Paralelo | Questões Organizacionais | 4 | 4 | Passivo: caso haja sobrecarga dos envolvidos, o Plano de Projeto deverá ser refatorado
Programadores iniciantes terem problemas com Android | Riscos Técnicos de Qualidade e Desempenho | 3 | 5 | Mitigação: equipe estudou e continuará estudando a linguagem até o final do projeto
Falta de Rede | Riscos Externos | 2 | 3 | Evitar: a equipe não conseguirá prever este risco e realizara adaptações momentâneas
Não Comparecimento em Reuniões | Riscos Organizacionais | 1 | 2 | Evitar:  equipe não conseguirá prever este risco e realizara adaptações momentâneas
Doença | Riscos Externos | 1 | 2 | Evitar: equipe não conseguirá prever este risco e realizara adaptações momentâneas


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

Com base na tabela acima, concluímos que os riscos que devem ter mais atenção são aqueles em vermelho, possuindo exposição 15, 16, 20 ou 25. Os amarelos possuem exposição média e os verdes, exposição pequena. Já os riscos Cronograma Apertado, Programadores Iniciantes e Atividades em Paralelo deverão receber maior atenção durante o projeto. A Tabela de Riscos encontra-se ordenada na forma decrescente de prioridade de tratamento dos riscos.

###5.7 Necessidades, Ambiente de trabalho, formas de coleta e armazenamento dos dados

Devido à escassa quantidade de tempo para a equipe se reunir, foi decidido que o tempo de encontro semanal será destinado a reuniões para resolver assuntos relevantes. Portanto, boa parte da implementação e execução do projeto será realizado em computadores pessoais dos envolvidos, utilizando plataformas open sourse utilizando sistemas de controle de versão para o gerenciamento do projeto.

Outra necessidade observada foi de utilizar sistemas operacionais de núcleo Linux para a melhor performance da ferramenta Android SDK. Optou-se pelo uso do LinuxMint, que foi instalado no computador pessoal de todos os integrantes da equipe, juntamente com o Android SDK. Para o armazenamento, coleta  distribuição dos dados foi escolhido o Git como ferramenta de Gerência de Configuração. Mais informações no [Plano de Gerenciamento da Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o).

6. Planejamento da Comunicação
-------------------------------	

Qualquer tipo de comunicação entre os integrantes do projeto deverá ser formalizada no GitHub. Atas e agendas de reuniões deverão seguir formato indicado no Plano de Gerência de Configuração. As reuniões semanais devem ser marcadas pelo Gerente de Projetos, porém, reuniões emergenciais podem ser acionadas por qualquer integrante da equipe com pessoas relevantes para resolver o problema.

Todos os integrantes terão acesso livre a qualquer registro gerado durante o projeto, podendo criar e modificar os registro das comunicações, afim de esclarecer o que foi decidido, porém tais alterações devem ser feitas no GitHub a fim de serem recuperadas, caso necessário. Mais informações no [Plano de Gerência de Configuração](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Ger%C3%AAncia%20de%20Configura%C3%A7%C3%A3o).

As principais comunicações de cada área do projeto está descrita na sessão Comunicações do [PDS (Processo de Desenvolvimento de Projeto)](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Processo/PDS%20-%20DroidFoundry%20%26%207-Beats%20SoundWare.pdf).

7. Equipe, Responsáveis, Competências e Viabilidade
---------------------------------------------------

           Nome             |            Papel           | Responsável por | Competências
-----------------------------|----------------------------|--------------|---------
Gabriela Aimée Guimarães    | Gerente de Configuração     | *Product Owner*  | [LinkedIn de Gabriela](https://br.linkedin.com/pub/gabriela-aim%C3%A9e-guimar%C3%A3es/b6/430/450)
Gleibson Wemerson Silva Borges  | Gerente de Projetos    | *Scrum Team*     | [LinkedIn de Gleibson](https://br.linkedin.com/in/GleibsonSilva)
Gustavo Moraes dos Santos   | Gerente de Testes          | *Scrum Master*   | [LinkedIn de Gustavo](https://br.linkedin.com/in/gustavosotnas)
Hiago Augusto Koziel Rahmig | Gerente de Requisitos      | *Scrum Team*     | [LinkedIn de Hiago](https://www.linkedin.com/profile/view?id=420823811&authType=NAME_SEARCH&authToken=0V1R&locale=pt_BR&trk=tyah&trkInfo=clickedVertical%3Amynetwork%2Cidx%3A1-1-1%2CtarId%3A1432789904666%2Ctas%3Ahiag)
Paulo de Oliveira Neto      | Desenvolvedor e Mantenedor | *Scrum Team*     | [LinkedIn de Paulo](https://br.linkedin.com/in/PauloOliveira5)
Pedro Henrique Silva Farias | Desenvolvedor e Mantenedor | *Scrum Team*     | [LinkedIn de Pedro](https://br.linkedin.com/in/PedroDrim)
Renan Ofugi Mikami          | Gerente de Testes          | *Scrum Team*     | [LinkedIn de Renan](https://br.linkedin.com/pub/renan-ofugi/77/7b3/b43)
Julliany Alves da Silva     | Arquiteta de Software e Qualidade | *Scrum Team*     | [LinkedIn de Julliany](https://www.linkedin.com/profile/view?id=282441747&authType=NAME_SEARCH&authToken=oYXM&locale=pt_BR&trk=tyah&trkInfo=clickedVertical%3Amynetwork%2Cidx%3A1-1-1%2CtarId%3A1432785285907%2Ctas%3Ajuliann)

Atividades do Product Owner, do Scrum Master e dos Scrum Team:

      Tipo        |        Papel
------------------|----------------------
Produt Owner  | Otimizar o produto para atingir objetivos específicos preestabelecidos; Ter conhecimentos sobre a melhor forma de desenvolvimento do produto; Saber calcular o esforço envolvido nas atividades planejadas; Desenvolver um bom relacionamento com a equipe de desenvolvimento; Direcionar o desenvolvimento do produto para um objetivo o mais próximo possível da necessidade do usuário final; Ter uma visão sistêmica da organização e sobre o retorno do investimento; Gerir o Product Backlog; Facilitar a comunicação entre as áreas.
Scrum Master  | Viabilizar que o time siga as metas e o processo definido; Auxiliar o Product Owner; Facilitar comunicação entre as áreas afins e o Product Owner, bem como as reúniões pré-definidas; Resolver eventuais conflitos durante o desenvolvimento; Promover motivação da equipe.
Scrum Team    | Ter visão sistêmica da organização; Conhecer ferramentas de desenvolvimento; Gerir tempo e execução das Sprints; Seguir a risca o planejado com organização e colaboração com o restante da equipe;

Partindo dos fatores apresentados até o momento e com a aprovação dos professores, o Projeto foi considerado viável, pois apresenta prazos e metas coerentes com a capacidade dos integrantes e sua aprovação foi realizada e registrada na pasta de [Registros de Aprovação](https://github.com/gabrielaimeeg/DroidMetronome/tree/master/Projeto/anexos/registros%20de%20aprova%C3%A7%C3%A3o).

8. Aprovação do Plano de Projeto
-----------------------------
São responsáveis pela aprovação deste plano, todos os componentes da equipe:

- Gabriela Aimée Guimarães; 
- Gustavo Moraes dos Santos; 
- Gleibson Wemerson Silva Borges; 
- Hiago Augusto koziel Rahmig; 
- Julianny Alves da Silva; 
- Paulo de Oliveira Neto;
- Pedro Henrique Silva Farias;
- Renan Ofugi Mikami. 

De acordo com as informações mensuradas por este plano, destaca-se a viabilidade em produzir o produto pleiteado, considerando os aspectos técnicos, de pessoal, financeiros e cronológicos levantados.
Ficam acordadas as partes sobre o cumprimento deste plano ao longo de toda sua execução, para efetivação do acordo e entrega do produto final solicitado.

![termo de aprovação plano GPR](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Projeto/anexos/registros de aprovação/DroidMetronome_Aprovação do Plano de Projeto.jpg)