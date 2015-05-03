DroidMetronome
=================================
<!--Os documentos Termo de Abertura e Documento de Visão foram resumidos neste único documento, visando eliminar a quantidade de documentação do Scrum-->

Índice Analítico
----------------

* 1. [Justificativas e Objetivos](#1-justificativas-e-objetivos)
* 2. [Alinhamento Estratégico](#2-alinhamento-estratégico)
* 3. [Identificação do Projeto](#3-identificação-do-projeto)
* 4. [Perfil dos Utilizadores e Mercado](#4-perfil-dos-utilizadores-e-mercado)
* 5. [Necessidades, ambiente de trabalho, formas de coleta e armazenamento dos dados](#5-necessidades,-ambiente-de-trabalho,-formas-de-coleta-e-armazenamento-dos-dados)
* 6. [Escopo do Produto](#6-escopo-do-produto)
    * 6.1. [Casos de Uso Iniciais](#61-casos-de-uso-iniciais)
    * 6.2. [Sumário das Capacidades](#62-sumário-das-capacidades)
* 7. [Não-Escopo](#7-não-escopo)
* 8. [Escopo do Projeto](#8-escopo-do-projeto)
    * 8.1. [Premissas](#81-premissas)
    * 8.2. [Restrições](#82-restrições)
    * 8.3. [Monitoramento](#83-monitoramento)
    * 8.4. [Ciclo de Vida e Metodologia](#84-ciclo-de-vida-e-metodologia)
    * 8.5. [Cronograma, Custos, Marcos e Entregáveis](#85-cronograma-custos-marcos-e-entregáveis)
    * 8.6. [Análise de Riscos Iniciais](#86-análise-de-riscos-iniciais)
    * 8.7. [Planejamento da Comunicação](#87-planejamento-da-comunicação)
    * 8.8. [Equipe, Responsabilidades e Partes Interessadas](#88-equipe-responsabilidades-e-partes-interessadas)

1. Justificativas e Objetivos
-----------------------------
Projeto de Software apresentado como trabalho para obtenção de aprovação na disciplina de Arquitetura de Software, Gerência de Configuração de Software, Gerência de Projeto de Software, Manutenção de Software, Qualidade de Software, e Verificação e Validação, no 5º período do semestre 2015/1 do curso de Engenharia de Software da Universidade Federal de Goiás.
O projeto possui objetivo acadêmico e de aprendizado. Sua realização acarretará experiência e crescimento acadêmico e pessoal para os envolvidos.

2. Alinhamento Estratégico
-----------------------------
Um projeto pequeno, porém completo, foi a estratégia utilizada na escolha do software, pois cumpre com os objetivos e é viável em um período semestral. O desafio de desenvolver o DroidMetronome® não está na implementação de suas funcionalidades, uma vez que o desafio de desenvolver um aplicativo de metrônomo para dispositivos móveis não é muito grande e que também já existem vários aplicativos que realizam a mesma tarefa. O desafio está no atendimento aos seus atributos de qualidade.

3. Identificação do Projeto
-----------------------------
DroidMetronome® é um aplicativo para a plataforma Android que simula funções de um metrônomo. Metrônomo é um relógio que mede o tempo (andamento musical), produzindo pulsos de duração regular, podendo ser utilizado para fins diversos.

4. Perfil dos Utilizadores e Mercado
-----------------------------
Um metronomo, de forma geral, pode ser utilizado tanto por músicos profissionais, quanto por iniciantes nos estudos musicais. Fonoaudiólogos e musicoterapeutas também fazem parte do público beneficiado pela criação de metronomos elétricos.

A substituição do metrônomo analógico (de pêndulo) pelo metrônomo elétrico e a necessidade de portabilidade do aparelho acarrentou em uma maior procura por aparelhos que se adaptavam ao dia-a-dia do público alvo. A adaptação do aparelho à plataforma Android mostra-se uma estratégia inteligente de mercado, já que este é o sistema operacional mais utilizado no mundo.

Embora já existam produtos com a mesma proposta no mercado, o DroidMetronome® visa prover qualidade e suporte ao usuário que optar por este aplicativo, além de cumprir com o objetivo acadêmico principal.

5. Necessidades, Ambiente de trabalho, formas de coleta e armazenamento dos dados
-----------------------------
Analisando a aplicabilidade de métodos iterativos com a implementações do modelo de qualidade de processo de software brasileiro, o MPS.BR, houve a necessidade de planejar nosso primeiro projeto de melhoria do processo de desenvolvimento de software da DroidFoundry® aplicando a metodologia Scrum para alcançar o nível de maturidade G do MPS.BR, juntamente com o processo de Verificação e Validação (Nível D). Apesar de todo o esforço de simplificação, mantivemos as bases conceituais e melhores práticas que fundamentam o Scrum, fazendo adaptações onde o Scrum não contempla para determinados requisitos em processos do nível G do MPS.BR. 

Devido à escassa quantidade de tempo para a equipe se reunir, foi decidido que o tempo de encontro semanal será destinado a reuniões para resolver assuntos relevantes. Portanto, boa parte da implementação e execução do projetoserá realizado em computadores pessoais dos envolvidos, utilizando plataformas open sourse e compartilhados utilizando sistemas de controle de versão para o gerenciamento do projeto.

Outra necessidade observada foi de utilizar sistemas operacionais de núcleo Linux para a melhor performance da ferramenta Android SDK. Optou-se pelo uso do LinuxMint, que foi instalado no computador pessoal de todos os integrantes da equipe, juntamente com o Android SDK. Para o armazenamento, coleta  distribuição dos dados foi escolhido o Git como ferramenta de Gerência de Configuração. Mais informações no [Plano de Gerenciamento da Configuração](../[Scrum] Plano de Gerência de Configuração).

6. Escopo do Produto
-----------------------------
Um metrônomo é um relógio que mede o tempo andamento musical produzindo pulsos de duração regular, ele pode ser utilizado para fins de estudo ou interpretação musical. O projeto visa a produção de um metrônomo eletrônico em formato de aplicativo para celulares Android. 
Produto direcionado para músicos, cujo o problema é solucionar o treinamento, aprendizado e execução de músicas com um padrão desejável.

O DroidMetronome é uma aplicação android que tem como objetivo facilitar todas as necessidades dos seus usuários em questão de compasso e 
ritmo musical.

Deverá ser possível definir tipos diferentes de compassos, definir velocidade dos compassos, escolha de figuras rítmicas, escolha de um tipo de som para reprodução, definição de timer para reprodução contínua, habilitar ou desabilitar opções de LED e de vibração, definir modo auto-lock e deverá fazer integração com redes sociais.
## 6.1 Casos de Uso Iniciais

![Casos de USO DroidMetronome](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronomeANTIGO/master/diagramas/Diagrama%20de%20caso%20de%20uso%20UML%20DroidMetronome.png)

### 6.2 Sumário das Capacidades

A principais funcionalidades do DroidMetronome serão:

|       Capacidade        |                                               Descrição                                                |
|-------------------------|--------------------------------------------------------------------------------------------------------|
| Definir Compasso        | Possibilita o usuário de definir um padrão para os pulsos e repousos.                                  |
| Definir Velocidade      | Possibilita o usuário aumentar ou diminuir a quantidade de batidas por unidade de tempo.               |
| Definir Toque           | Possibilita a mudança do tipo de som que o metrônomo faz quando emite o pulso.                         |
| Escolher Figura rítmica | Possibilita o usuário escolher a figura rítmica do compasso (subdivisões do compasso) para a execução. |
| Definir Timer           | Possibilita a escolha de uma contagem regressiva de tempo para a execução do metrônomo.                |


7. Não-Escopo
-----------------------------
Não pertence ao escopo deste produto a criação de plataformas físicas alternativas para o metrônomo, a criação de ritmos ou sons alternativos para o metrônomo e conexão com a Internet no aplicativo.

8. Escopo do Projeto
-----------------------------

### 8.1 Premissas

* Os professores disponibilizarão um documento da especificação do Projeto Integrador para informação do que será avaliado durante e após o término dos projetos.
* Os professores darão *feedback* durante o andamento do projeto e solucionarão dúvidas a respeito do desenvolvimento.
* Um membro da equipe substituirá outro membro caso este não possa cumprir com o cronograma por motivos externos.

### 8.2 Restrições

* O projeto 1 deve ser completado em 1 mês.
* A equipe deve se comprometer aos compromissos, comparecer à reuniões e se dedicar para entregar produtos no prazo.
* A equipe não deve perder tempo na tentativa de implementar funcionalidades que não sejam relevantes.

### 8.3 Monitoramento

Com o objetivo de acompanhar andamento do projeto relacionando o que está sendo feito, o que já está pronto e o que falta fazer dentro do cronograma estabelecido, será realizado um Gráfico de BurnDown. O gráfico gera uma curva ideal, que representa os artefatos certos entregue nos dias programados. A medida que o projeto evolui a curva real é criada. Caso esta esteja acima da curva ideal, o projeto está atrasado; caso esta esteja abaixo da linha ideal, o projeto está adiantado. Quando mais afastada a linha real está da ideal, mais fora do prazo e do controle seu projeto se encontra.

### 8.4 Ciclo de Vida e Metodologia

Com a escolha do Scrum, equipe precisou ser dividida em 3 grupos distintos e auto-organizáveis: o Product Owner (responsável por maximizar o valor do produto e do trabalho do Time de Desenvolvimento), o Scrum Master (responsável pela comunicação entre o Product Owner e os Desenvolvedores e por garantir que o Scrum seja entendido e aplicado corretamente) e os Desenvolvedores (responsável por implementar o sistema produtos de software executáveis).

O responsável pela gerência de projetos é o Product Owner, no qual esta primeira área de processo é completamente atendida pelo Scrum para o nível F do MPS.BR, sem a necessidade de adaptação; já gerência de requisitos também é atendida, porém foi necessária realizar algumas adaptações ao Scrum para atender aos requisitos de processo do MPS.BR nível F. O Scrum Master é composto pelo gerente de configuração (no qual tivemos que fazer adaptações de impacto no Scrum pois ele não atende em sua totalidade a área de processo). A equipe de desenvolvimento (Scrum Team), composta pelo arquiteto, testador, gerente de requisitos e os desenvolvedores. Os papéis estão dividos entre a equipe no subitem [11.9](#119-equipe-responsabilidades-e-partes-interessadas).

![Ciclo de Vida - DroidMetronome](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronomeANTIGO/master/diagramas/DroidMetronome-Scrum.png)


### 8.5 Cronograma, Custos, Marcos e Entregáveis

O tempo determinado para a execução do projeto foi pré-definido pela Prof. Adriana, de forma que esta primeira etapa terá duração máxima de 30 dias, a partir do dia 04/05, sendo que o tempo máximo de duração de cada sprint será de duas semanas. Sendo assim, dia 18/05 ocorrerá o término do primeiro sprint e o início do segundo sprint.

A definição os backlogs do produto e divisão das histórias de usuário por sprint será avaliada durante a Sprint Planning 1 e detalhada no Sprint Planning 2; que serão realizados no início de cada uma das duas sprints.

Para o projeto Scrum o será necessário a entrega dos casos de uso especificados abaixo, em que CSU se refere aos casos de uso. Os artefatos da EAP representam os entregáveis de cada área durante o projeto. Por se tratar de metodologia iterativa e incremental, alguns artefatos serão gerados mais de uma vez, enquanto outros serão apenas revisados e validados na segunda iteração; isto é definido baseado no Ciclo de Vida. 

**Tabela de Entregáveis**

Metodologia | Data Início | Data Final | Entregáveis
---------|-------------|------------|------------
Scrum | 04/05 | 01/06 | CSU1, CSU2, CSU3, CSU4, CSU5, CSU6, CSU7


**Estrutura Analítica do Projeto(EAP)**
![EAP DroidMetronome](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronomeANTIGO/master/diagramas/EAP%20DroidMetronome.png)

Como não serão adquiridos itens de hardware para o projeto, serão usadas apenas ferramentas de software gratuitas e *open source* definidas no item e a equipe do projeto possui interesse apenas acadêmico com o software, o produto **não tem custo** financeiro para seu desenvolvimento.

Os marcos do projeto foram definidos como sendo no final de cada sprint, antes de cada baseline do projeto, ou seja, durante o projeto Scrum haverão dois marcos importantes: final da sprint 1 e final da sprint 2. Nestes deverão ocorrer as etapas de avaliação e análise se o Plano está sendo seguido e se os atributos de qualidade necessários para o sucesso do projeto estão sendo atingidos. Tais análises e medições devem estar sendo documentadas e registradas nos marcos do projeto, antes da criação das baselines.

### 8.6 Análise de Riscos Iniciais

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
![Tabela de Exposição DroidMetronome](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronomeANTIGO/4eed93c5e5969ab2042c12c728c2adfe0349baca/diagramas/Tabela%20Exposi%C3%A7%C3%A3o%20-%20DroidMetronome.png)

##### Legenda

Número | Prioridade
|------|--------|
|1 | Muito Baixo |
|2 | Baixo|
|3 | Médio|
|4 | Alto|
|5 | Muito Alto|

Com base na tabela acima, concluímos que os riscos que devem ter mais atenção são aqueles em vermelho, possuindo exposição 15, 16, 20 ou 25. Os amarelos possuem exposição média e os verdes, exposição pequena. Ou seja, os riscos Cronograma Apertado, Programadores Iniciantes e Atividades em Paralelo deverão receber atenção durante o projeto.

### 8.7 Planejamento da Comunicação
Qualquer tipo de comunicação entre os integrantes do projeto deverá ser formalizada no GitHub. Atas e agendas de reuniões deverão seguir formato indicado no Plano de Gerência de Configuração. As reuniões semanais devem ser marcadas pelo Gerente de Projetos, porém, reuniões emergenciais podem ser acionadas por qualquer integrante da equipe com pessoas relevantes para resolver o problema. 

Todos os integrantes terão acesso livre a qualquer registro gerado durante o projeto, podendo criar e modificar os registro das comunicações, afim de esclarecer o que foi decidido; porém, tais alterações devem ser feitas no GitHub a fim de serem recuperadas, caso necessário. Mais informações no Plano de Gerência de Configuração.

### 8.8 Equipe, Responsabilidades e Partes Interessadas

|            Nome             |            Email             |            Papel           | Responsável por |
|-----------------------------|------------------------------|----------------------------|------------------|
| Gabriela Aimée Guimarães    | gabrielaimeeg@hotmail.com    | Gerente de Projetos        | *Product Owner*  |
| Gustavo Moraes dos Santos   | gustavo_moraiss@hotmail.com  | Gerente de Configuração    | *Scrum Master*   |
| Hiago Augusto Koziel Rahmig | hiagokoziel100@gmail.com     | Gerente de Requisitos      | *Scrum Team*     |
| Paulo de Oliveira Neto      | pauloesgyn@gmail.com         | Desenvolvedor e Mantenedor | *Scrum Team*     |
| Pedro Henrique Silva Farias | pedrohenriquedrim@gmail.com  | Desenvolvedor e Mantenedor | *Scrum Team*     |
| Renan Ofugi Mikami          | renangyn2010@hotmail.com     | Gerente de Testes          | *Scrum Team*     |
| Julliany Alves da Silva     | julianny.alves@hotmail.com   | Arquiteta de Software      | *Scrum Team*     |