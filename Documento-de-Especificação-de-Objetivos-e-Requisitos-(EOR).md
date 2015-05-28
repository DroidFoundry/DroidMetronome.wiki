DroidMetronome
===================

Índice Analítico
-----------------

* 1. [Introdução](#1-introdução)	
    * 1.1 [Objetivos](#11-objetivos)	
    * 1.2 [Público Alvo](#12-público-alvo)	
    * 1.3 [Organização do documento](#13-organização-do-documento)	
    * 1.4 [Definição de Siglas e Nomenclaturas](#14-definição-de-siglas-e-nomenclaturas)		
* 2. [Descrição do problema e do sistema](#2-descrição-do-problema-e-do-sistema)
    * 2.1 [Identificação e missão do Sistema](#21-identificação-e-missão-do-sistema)	
    * 2.2 [Domínio do problema e contexto de sua aplicação](#22-domínio-do-problema-e-contexto-de-sua-aplicação)	
    * 2.3 [Descrição dos interessados do sistema](#23-descrição-dos-interessados-do-sistema)	
    * 2.4 [Levantamento e Avaliação dos Requisitos](#24-levantamento-e-avaliação-dos-requisitos)	
* 3. [Requisitos e restrições não funcionais](#3-requisitos-e-restrições-não-funcionais)
    * 3.1 [Requisitos e Restrições de Usabilidade (RUS)](#31-requisitos-e-restrições-de-usabilidade-rus)	
    * 3.2 [Requisitos e Restrições de Interface Homem-Computador (RHIC)](#32-requisitos-e-restrições-de-interface-homem-computador-rhic)	
    * 3.3 [Requisitos e Restrições de Interface Externa (RIEX)](#33-requisitos-e-restrições-de-interface-externa-riex)	
    * 3.4 [Requisitos e Restrições de Plataforma de Hardware (RPHW)](#34-requisitos-e-restrições-de-plataforma-de-hardware-rphw)	
    * 3.5 [Requisitos e Restrições de Plataforma de Software (RPSW)](#35-requisitos-e-restrições-de-plataforma-de-software-rpsw)	
    * 3.6 [Requisitos e Restrições de Desempenho (RDES)](#36-requisitos-e-restrições-de-desempenho-rdes)	
    * 3.7 [Requisitos e restrições de disponibilidade (RDIS)](#37-requisitos-e-restrições-de-disponibilidade-rdis)	
    * 3.8 [Requisitos e Restrições de Segurança (RSEG)](#38-requisitos-e-restrições-de-segurança-rseg)	
    * 3.9 [Requisitos e Restrições de Manutenibilidade (RMAN)](#39-requisitos-e-restrições-de-manutenibilidade-rman)	
    * 3.10 [Requisitos e Restrições de Documentação (RDOC)](#310-requisitos-e-restrições-de-documentação-rdoc)
* 4. [Casos de Uso e Requisitos Funcionais](#4-casos-de-uso-e-requisitos-funcionais)	
    * 4.1 [Diagramas de Caso de Uso e Lista de casos de uso](#41-diagramas-de-caso-de-uso-e-lista-de-casos-de-uso)	
    * 4.2 [Descrição de Casos de Uso](#42-descrição-de-casos-de-uso)	
* 5. [Requisitos Futuros (RFUT)](#5-requisitos-futuros-rfut)	
* 6. [Referências cruzadas complementares](#6-referências-cruzadas-complementares)	
* 7. [Aprovação Formal](#7-aprovação-formal)	
* 8. [Bibliografia](#8-bibliografia)		

## 1. Introdução
--------------
Este documento se refere à documentação realizada do processo de gerenciamento de requisitos do sistema “DroidMetronome”. Visando estar realizando a especificação e detalhamento dos requisitos coletados na atividade de elicitação do processo de gerência de requisitos.
### 1.1 Objetivos
Este documento tem os seguintes objetivos:

Definir os interessados no sistema e as suas necessidades que devem ser satisfeitas pelo sistema a ser desenvolvido;

Derivar os casos de uso e requisitos do sistema de forma a orientar a equipe de que será responsável pelo seu desenvolvimento;

Estabelecer um contrato para negociação e concordância entre todos os interessados;

Reduzir retrabalho com projeto, codificação e teste através da especificação detalhada dos requisitos;

Prover uma base para avaliação de prazos e custos de desenvolvimento;

Facilitar a transferência dos produtos do desenvolvimento para novos usuários, novos clientes, novos ambientes operacionais e novas equipes de desenvolvimento e manutenção;

Prover uma base para a evolução futura do sistema a partir de uma versão aprovada (linha de base) deste documento. 

### 1.2 Público Alvo
O público-alvo deste documento são:

Engenheiros responsáveis pela coordenação deste projeto, podendo estes serem engenheiros de requisitos, engenheiros de projeto, e demais engenheiros envolvidos;

Desenvolvedores e programadores envolvidos no projeto;

Usuários finais do projeto;

Possíveis futuros novos envolvidos que necessitarão compreender o sistema e suas funcionalidades;

Demais envolvidos no projeto;

### 1.3 Organização do documento
Inicialmente é realizado uma breve introdução a respeito deste documento, sua função, à quem é destinado e aos interessados que terão acesso a ele. Em seguida é gerado uma descrição do problema e do sistema, de forma a analisar o problema a ser resolvido, a descrição dos interessados no sistema e como está a situação atual. Logo após são apresentados os casos de uso do sistema somado aos requisitos funcionais deste. Em seguida são apresentados os requisitos e as restrições não funcionais do sistema. Após os requisitos do sistema, é feito uma análise dos requisitos futuros do software. Para concluir, é realizado uma aprovação formal deste documento pela empresa desenvolvedora deste sistema.

### 1.4 Definição de Siglas e Nomenclaturas
Isócrono: De duração igual;

EOR: Documento de especificações de objetivos e requisitos; 

BPM: Métrica utilizada para quantificar a velocidade dos batimentos do metrônomo, sendo este medido em x batidas por minuto. 

Modo LED: Modo onde cada batimento do sistema liga e desliga a lanterna do dispositivo;

Modo vibratório: Modo onde cada batimento do sistema faz o do dispositivo vibrar;

Modo Auto-Lock: Modo onde o aparelho fica incapacitado debloquear a tela enquanto o aplicativo estiver acionado;

Figura rítmica: As figuras rítmicas, ou figuras musicais são símbolos usados para representar uma duração sonora que terão uma proporção na duração entre elas. As figuras rítmicas são: breve (8 tempos), semibreve (4 tempos), mínima (2 tempos), semimínima (1 tempo), colcheia (1/2 tempo), semicolcheia (1/4 tempo), fusa (1/8 tempo), semifusa (1/16 tempo) e quartifusa (1/32 tempo);

Compasso: O compasso é uma forma de dividir quantitativamente em grupos os sons de uma composição musical, com base em pulsos e repousos. Alguns exemplos de compassos são o 4/4 (o mais utilizado), ¾, 12/8 e outros. 

## 2. Descrição do problema e do sistema
-----------------------------------------
### 2.1 Identificação e missão do Sistema
Consiste em um sistema mobile para a plataforma especifica Android, ou seja, um aplicativo que funciona como um relógio que irá produzir pulsos de durações regulares e exatas, conforme parâmetros de velocidade dinâmica estabelecida pelos usuários. Sendo estes usuários cantores, compositores, maestros, arranjadores e instrumentistas para determinar a velocidade de uma música ou parte dela, a ser seguida por todos que devem executá-la. 

### 2.2 Domínio do problema e contexto de sua aplicação
Quando um musico está preocupado com a parte técnica da execução, muitas vezes não consegue manter as constâncias das pulsações, ou seja, os tempos que interpreta não são isócronos. O uso deste sistema chamado DroidMetronome auxilia os estudantes e profissionais a vencer tais dificuldades, mantendo o compasso correto. Isso também ajuda o musico a manter concentração independente das distrações externas. Para baixistas e bateristas em particular é importante manter a pulsação correta para mantê-los na linha com o restante do arranjo. O DroidMetronome é extremamente importante para gravações de músicas, samplers, shows com playback ou grooves eletrônicos. 


###2.3 Descrição dos interessados do sistema

| Interessado(s) 	| Descrição 	|
|:----------------:	|---------	|
|Gerente de requisitos 	|O gerente de requisitos deve desenvolver este EOR buscando uma melhor coerência e detalhamento deste para o compreendimento de todos os interessados e rastreamentos dos requisitos aqui levantados.|
|Arquiteto de Software |Com base neste EOR, será feito a compreensão dos requisitos e restrições para tomadas de decisões na fase de design e construção do sistema.|
|Gerente de Projetos   |Para definição do plano de projeto e estimativas de recurso.|
|Desenvolvedores       |Os desenvolvedores se utilizam do EOR para compreender, através do detalhamento dos requisitos, qual solução que deve ser tomada em forma de código para atender tais requisitos.|
|Gestor da Qualidade   |Através deste EOR o gestor estará medindo a conformidade entre as necessidades do sistema e o processo adotada para o solucionamento das mesmas.|
|Verificador e Validador|Tais interessados, podendo ser distintos um do outro, buscarão validar este EOR juntamente com a qualidade de processo e produto.|

###2.4 Levantamento e Avaliação dos Requisitos

O Product Owner foi o responsável pelo levantamento dos requisitos, tal levantamento foi feito e documentado na ata de reunião para aprovação do EOR, em que toda a equipe estava presente, garantindo que os requisitos estivessem de acordo com a necessidade do fornecedor destes. Como resultado deste levantamento, foi elaborado este documento e sua aprovação foi registrada no documento de Aprovação do EOR, onde se encontra os critérios de avaliação dos requisitos. O monitoramento dos requisitos serão registrados via Relatório de Monitoramento da Gerência de Projetos e este documento será revisado a cada sprint, podendo ser alterado caso haja justificativa no relatório. 

## 3. Requisitos e restrições não funcionais 
--------------------------------------------

**CSU1**- Executar metrônomo

**CSU2**- Reproduzir compasso

**CSU3**- Definir compasso

**CSU4**- Definir velocidade

**CSU5**- Definir som

**CSU6**- Definir Timer

**CSU7**- Escolher Figura Rítmica

**CSU8**- Abrir Configurações

**CSU9**- Visualizar Informações

**CSU10**- Definir Modo Vibratório

**CSU11**- Definir Modo LED

**CSU12**- Definir Modo Auto-Lock

**CSU13**- Integrar com Redes Sociais

--------------------------------------------
### 3.1 Requisitos e Restrições de Usabilidade (RUS)
| Ref. 	|              Descrição                                               	| Caso de Uso     	|
|------	|-------------------------------------------------------------------	|-----------------	|
| RUS1 	| O usuário pode definir a velocidade do metrônomo dentro de um intervalo de 1 a 300 bpms.                                             	| CSU4            	|
| RUS2 	| O timer de funcionamento do metrônomo pode estar dentro de 1 a 15 minutos.                                                           	| CSU6            	|
| RUS3 	| Os sons das batidas, vibrações e luzes LED podem ocorrer individuais ou simultaneamente.                                             	| CSU5, CSU10, CS11 	|
| RUS4 	| O numerador do compasso não pode ser maior que 16 e o denominador do compasso só pode ser um número exponencial de 2 (como 1, 2, 4, 8, 16...) e não pode ser maior que 32 	| CSU3            	|
| RUS5 	| O sistema deve inicializar com valores padrões de compasso 4/4 e velocidade 120 bpms e um som padrão. 	| CSU1            	|
| RUS6 	| O sistema deve inicializar com a Semimínima como figura rítmica padrão. 	| CSU1            	|
| RUS7 	| A figura rítmica pode possuir os valores de  4 tempos (semibreve), 2 tempos (mínimia), 1 tempo (semínimia), 1/2 tempo (colcheia) ou 1/4 (semicolcheia). 	| CSU1            	|

### 3.2	Requisitos e Restrições de Interface Homem-Computador (RHIC)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RIHC1 	| Não é aceito nenhuma entrada que contenha caracteres especiais, não possui suporte para entradas via teclado. As entradas que precisam ser fornecidas serão inseridas através de parâmetros pré-definidos. 	| Todos. 	|
| RIHC2 	| Deve estar visível na tela principal do sistema a velocidade do compasso e qual compasso está sendo utilizado.                                                                                            	| CSU1, CSU3,CSU4                           	|
| RIHC3 	| Deve ser utilizado “Google Material Design” para a interface.                                                                                                                                             	| Usado em toda a interface.                	|

### 3.3 Requisitos e Restrições de Interface Externa (RIEX)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RIEX1 	| O software do sistema deve ser integrado com as redes sociais e publicar (apenas quando emitido o comando pelo usuário) nelas a utilização do sistema pelo usuário.| CSU13	|

### 3.4 Requisitos e Restrições de Plataforma de Hardware (RPHW)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RPHW1 	| O aparelho deverá ter um processador acima de 1 ghz.          | Todos	|

### 3.5 Requisitos e Restrições de Plataforma de Software (RPSW)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RPSW1 	| O aparelho deve ter o sistema operacional 4.0 (Kit Kat) ou superior | Todos	|

### 3.6 Requisitos e Restrições de Desempenho (RDES)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RDES1 	| O sistema não pode travar/encerrar o processo com frequência.  | Todos	|
| RDES2 	| O compasso deve ser preciso e tocado aproximadamente simultâneo, não podendo ficar fora do ritmo do som do compasso. | Exceção do compasso.	|

### 3.7 Requisitos e restrições de disponibilidade (RDIS).
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RDIS1 	| O aplicativo deve inicializar por completo em até 3 segundos.  | Inicialização|

### 3.8 Requisitos e Restrições de Segurança (RSEG)
| Ref.  	|              Descrição                      	| Caso de Uso 	|
|-------	|------------------------------------------	|-------------	|
| RSEG1 	| Ao se conectar com as redes sociais e for ser feita alguma publicação, sempre pedir permissão. 	| CSU13|
| RSEG2 	| Pedir permissão apenas para postar no mural.        | CSU13       	|
| RSEG3 	| Não invadir dados de aplicações que estão integradas ao metrônomo.   | CSU13       	|
| RSEG4 	| Não acessar as redes sociais sem a devida autorização.       | CSU13       	|
| RSEG5 	| Não compartilhar dados pessoais do usuário com as redes integradas.              | CSU13       	|

### 3.9 Requisitos e Restrições de Manutenibilidade (RMAN)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RMAN1 	|Será utilizado a ferramenta Javadoc para padronizar e facilitar o entendimento do código-fonte | Todos|

### 3.10 Requisitos e Restrições de Documentação (RDOC)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RDOC1 	|Devem ser lançadas as notas de release a cada nova baseline. | Não se aplica|

## 4. Casos de Uso e Requisitos Funcionais
---------------------------------

### 4.1 Diagramas de Caso de Uso e Lista de casos de uso

![](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Projeto/anexos/DroidMetronome_Diagrama%20de%20caso%20de%20uso.png)

Cor amarela: função primária do sistema de inicialização

Cor cinza: primeira iteração do SCRUM 

Cor azul: segunda iteração do SCRUM 

Cor vermelha: primeira iteração do PMBOK 

Cor verde: segunda iteração do PMBOK 


### 4.2 Descrição de Casos de Uso

**CSU1**- Executar Metrônomo

	Ator(es): Usuário

	Descrição: Neste caso de uso, o usuário inicializa o sistema DroidMetronome

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 1.1 | Possibilitar ao usuário inicializar o sistema para sua utilização. | Evidente |Alta  |

**CSU2**- Reproduzir compasso

	Ator(es): Usuário

	Descrição: Neste caso de uso, inicia-se as batidas do metrônomo com as configurações selecionadas pelo usuário.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 2.1 | Quando as configurações do metrônomo são definidas, o usuário inicia as batidas. | Evidente | Alta|

**CSU3**- Definir compasso

	Ator(es): Usuário

	Descrição: Neste caso de uso, o usuário define a divisão quantitativa de pulsos e repousos em uma composição musical.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 3.1 | Possibilitar ao usuário definir os padrões de pulsos e repousos. | Evidente |Alta  |

**CSU4**- Definir velocidade

	Ator(es): Usuário

	Descrição: Este caso de uso ocorre quando o usuário precisa modificar a velocidade dos batimentos do metrônomo, sendo estes medidos em BPM (batidas por minuto).

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 4.1 | Possibilitar ao usuário modificar a velocidade com que as batidas ocorrem antes de estas serem iniciadas. | Evidente |Alta  |
| RFUN 4.2 | O usuário pausa os batimentos para regular o intervalo das batidas | Oculta |Média  |

**CSU5**- Definir som

	Ator(es): Usuário

	Descrição: O usuário tem a possibilidade de selecionar alguns sons pré-definidos. Estes sons estarão já no “.apk”, de forma que o usuário possa selecionar o que mais lhe agradar. 

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 5.1 | Possibilitar ao usuário selecionar uma melodia de batida para tocar em um loop na velocidade selecionada. | Evidente |Alta  |

**CSU6**- Definir timer

	Ator(es): Usuário

	Descrição: O usuário tem a possibilidade de definir um tempo de duração das batidas.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 6.1 | Possibilitar que o usuário defina o tempo de duração das batidas, sendo este medido em minutos. | Evidente | Média |
| RFUN 6.2 | O usuário pode optar por pausar os batimentos antes do tempo pré-determinado. | Evidente | Média |

**CSU7**- Escolher figura rítmica

	Ator(es): Usuário

	Descrição: A figura rítmica é uma parte fundamental para o funcionamento de um metrônomo, sendo este o responsável por definir a duração do compasso.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 7.1 | O usuário tem a opção de selecionar uma figura  rítmica para definir o compasso. | Evidente | Alta|

**CSU8**- Abrir Configurações

	Ator(es): Usuário

	Descrição: As configurações mais avançadas do sistema estão agrupadas nas configurações do sistema. Estas configurações são visualizar informações, definir os modos vibratórios, LED, auto-lock e integrar com as redes sociais.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 8.1 | O usuário abre a aba das configurações do sistema para personalizar mais seu uso. | Evidente | Média|

**CSU9**- Visualizar informações sobre o aplicativo

	Ator(es): Usuário

	Descrição: Dentro das configurações será disponibilizado para o usuário algumas informações a respeito do sistema “DroidMetronome”. 

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 9.1 | O usuário tem a possibilidade de consultar as informações a respeito do sistema “DroidMetronome”. | Evidente | Média |

**CSU10**- Definir modo vibratório

	Ator(es): Usuário

	Descrição: O sistema contará com a possibilidade de além dos sons das batidas, o aparelho poderá vibrar de forma a acompanhar os batimentos.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 10.1 | Possibilitar que o usuário ative o modo vibratório, onde o aparelho vibrará a cada batimento. | Evidente | Baixa |

**CSU11**- Definir modo LED

	Ator(es): Usuário

	Descrição: Descrição: O sistema contará com a possibilidade de além dos sons das batidas e das vibrações do aparelho, o aparelho poderá acender e desligar a luz LED do aparelho de forma a acompanhar os batimentos.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 11.1 | Possibilitar que o usuário ative o modo LED, onde o aparelho acenderá e deligará a luz LED do aparelho a cada batimento. | Evidente | Baixa |

**CSU12**- Definir modo Auto-Lock

	Ator(es): Usuário

	Descrição: Durante a reprodução do aplicativo, o usuário tem a opção de bloquear o aplicativo para que a tela não seja bloqueada.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 12.1 | O usuário tem a possibilidade de ativar e desativar o modo Auto-Lock, no qual impede que o sistema entre em modo de descanso. | Evidente | Média|

**CSU13**- Integrar com redes sociais

	Ator(es): Usuário

	Descrição: O usuário tem a possibilidade de divulgar que está usando o sistema “DroidMetronome” para as redes sociais como Twitter, Facebook, Whattsapp entre outros.

	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 13.1 | O usuário pode compartilhar nas redes sociais que está utilizando o sistema “DroidMetronome”. | Evidente | Média|

## 5. Requisitos Futuros (RFUT)
---------------------------------

Este espaço é reservado para o surgimento de futuros requisitos.

| Ref.|   Descrição | Caso de Uso |
|-------|------------|---------------|
|  | |   |

## 6. Referências cruzadas complementares 
---------------------------------------------

_**Rastreabilidade entre requisitos Funcionais e Requisitos Não-Funcionais**_

![](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Projeto/anexos/DroidMetronome_Matriz%20de%20rastreabilidade%20Func%20X%20N%20Func.png)

_**Rastreabilidade entre requisitos Funcionais e Requisitos Funcionais**_

![](https://github.com/gabrielaimeeg/DroidMetronome/blob/master/Projeto/anexos/DroidMetronome_Matriz%20de%20rastreabilidade%20Func%20X%20Func.png)

_**Rastreabilidade entre casos de uso e código-fonte**_

A rastreabilidade bidirecional entre os casos de uso e o código-fonte estão descritos nos comentários Javadoc no código-fonte, disponível no repositório GitHub no seguinte [LINK](https://github.com/gabrielaimeeg/DroidMetronome/tree/master/DroidMetronome).
Para acessar o conteúdo do código-fonte é necessário ter a IDE "AndroidStudio", definida no Plano de Gerência de Configuração disponível no seguinte [LINK](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Plano%20de%20Gerência%20de%20Configuração).

## 7. Aprovação Formal 
---------------------------------------------

Por meio deste documento, confirmo que os requisitos aqui presentes abordam todas as áreas do sistema a ser desenvolvido e de requisitos futuros (sejam elas melhorias ou novas funcionalidades), de forma a desenvolver um software com qualidade e segurança. Confirmo também que este documento aborda todos os requisitos e funcionalidades de forma correta e clara ao que foi solicitado e ao que foi dito e pedido nas entrevistas, etnografias e questionários. Confirmo também que não há requisitos extras neste documento, todos os requisitos aqui citados foram requeridos e atendem à alguma funcionalidade necessária.

![aprovação eor](https://raw.githubusercontent.com/gabrielaimeeg/DroidMetronome/master/Projeto/anexos/registros%20de%20aprova%C3%A7%C3%A3o/DroidMetronome_%20Aprova%C3%A7%C3%A3o%20do%20EOR%20%28Sprint%202%29.jpg)

## 8. Bibliografia
---------------------------------------------

[1] Ronaldo Lopes de Oliveira, EOR – Modelo de Documento de Especificação de Objetivos e Requisitos de Software, Versão 2.0, abril de 2014.
Meta-Modelo usado como guia para definição do formato e conteúdo deste documento.

---------------------------------------------