DroidMetronome
===================

Índice Analítico
-----------------

Incluir índice de conteúdo do documento que estiver sendo elaborado
* 1. [Introdução](#1-introdução)	
    * 1.1 [Objetivos](#11-objetivos)	
    * 1.2 [Público Alvo](#12-público-alvo)	
    * 1.3 [Organização do documento](#13-organização-do-documento)	
    * 1.4 [Definição de Siglas e Nomenclaturas](#14-definição-de-siglas-e-nomenclaturas)	
* 2. [Descrição do problema e do sistema](#2-descrição-do-problema-e-do-sistema)
    * 2.1 [Identificação e missão do Sistema](#21-identificação-e-missão-do-sistema)	
    * 2.2 [Domínio do problema e contexto de sua aplicação](#22-domínio-do-problema-e-contexto-de-sua-aplicação)	
    * 2.3 [Descrição dos interessados do sistema](#23-descrição-dos-interessados-do-sistema)	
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
* 9. [Anexos](#9-anexos)	

## 1. Introdução

Esta seção deverá apresentar o documento ao leitor. O objetivo principal da introdução é descrever o documento e não o sistema, embora deva ser mencionado qual é o sistema e para qual empresa ou mercado ele será construído. O conteúdo a ser coberto na introdução está descrito nas subseções seguintes.	

### 1.1 Objetivos

Definir os objetivos do documento.	
Exemplo:	
Este documento tem os seguintes objetivos:	
•	Definir os interessados no sistema e as suas necessidades que devem ser satisfeitas pelo sistema a ser desenvolvido;	
•	Derivar os casos de uso e requisitos do sistema de forma a orientar a equipe de que será responsável pelo seu desenvolvimento;	
•	Estabelecer um contrato para negociação e concordância entre todos os interessados;	
•	Reduzir retrabalho com projeto, codificação e teste através da especificação rigorosa e completa dos requisitos;	
•	Prover uma base para avaliação de prazos e custos de desenvolvimento;	
•	Facilitar a transferência dos produtos do desenvolvimento para novos usuários, novos clientes, novos ambientes operacionais e novas equipes de desenvolvimento e manutenção;	
•	Prover uma base para a evolução futura do sistema a partir de uma versão aprovada (linha de base) deste documento.	

### 1.2 Público Alvo

Identificar o público alvo do documento, isto é, todos os perfis de pessoas que terão interesse na sua leitura. Os interesses de cada perfil na leitura do documento também devem ser descritos.

### 1.3 Organização do documento

Descrever suscintamente a organização do documento em seções e o conteúdo de cada seção. Não há necessidade de descer ao nível de subseções.

### 1.4 Definição de Siglas e Nomenclaturas

Definir e explicar sucintamente siglas e nomencalturas utilizadas neste documento.

## 2. Descrição do problema e do sistema
-----------------------------------------

Nesta seção o sistema objeto da especificação de requisitos deve ser descrito. O domínio do problema que deverá ser resolvido pelo sistema deve ser explicado e também as características específicas do problema no contexto da empresa em que o sistema deverá ser utilizado. As subseções seguintes podem ser colocadas no documento EOR para separar cada conteúdo específico, mas também pode ser usado um estilo de texto sem separação de subseções desde que todo o conteúdo seja coberto.

### 2.1 Identificação e missão do Sistema

Identificar o sistema objeto da especificação de requisitos e definir em poucas palavras qual é a missão do sistema que está sendo considerado neste documento.

### 2.2 Domínio do problema e contexto de sua aplicação

A descrição do domínio do problema deve complementar e detalhar a visão geral do domínio do problema identificando o contexto deste problema no ambiente alvo (ambiente do cliente alvo).
Exemplo:
Suponha que o domínio do problema seja a venda de produtos em um comércio varejista. Esta seção deverá explicar em que consiste o problema de vender produtos em uma empresa que atua no comércio varejista, ou seja, descrever genericamente quais são os processos de negócio envolvidos e seus objetivos. Além disso, o problema deve ser contextualizado mostrando as características específicas do problema na empresa alvo.

### 2.3 Descrição dos interessados do sistema

Descrever os perfis de cada interessado envolvido com o sistema.

| Interessado(s) 	| Descrição 	|
|:----------------:	|---------	|
| Nome do perfil do interessado. Por exemplo: (cliente, atendente, vendedor, gerente comercial, etc.) | Descrever o perfil do interessado e como se espera que seja sua interação com o sistema direta ou indiretamente. Por exemplo, o vendedor da loja é a pessoa que atende os clientes e registra as vendas que são feitas. |

## 3. Requisitos e restrições não funcionais 
--------------------------------------------

--------------------------------------------
### 3.1 Requisitos e Restrições de Usabilidade (RUS)
| Ref. 	|              Descrição                                               	| Caso de Uso     	|
|------	|-------------------------------------------------------------------	|-----------------	|
| RUS1 	| O usuário pode definir a velocidade do metrônomo dentro de um intervalo de 1 a 300 bpms.                                             	| CSU2            	|
| RUS2 	| O timer de funcionamento do metrônomo pode estar dentro de 1 a 15 minutos.                                                           	| CSU4            	|
| RUS3 	| Os sons das batidas, vibrações e luzes LED podem ocorrer individuais ou simultaneamente.                                             	| CSU3, CSU7, CS8 	|
| RUS4 	| O numerador do compasso não pode ser maior que 16 e o denominador do compasso só pode ser múltiplos de 2 e não pode ser maior que 32 	| CSU1            	|
| RUS5 	| O sistema deve inicializar com valores padrões de compasso 4/4 e velocidade 120 bpms e um som padrão. 	| Não se aplica.            	|

### 3.2	Requisitos e Restrições de Interface Homem-Computador (RHIC)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RIHC1 	| Não é aceito nenhum nenhuma que contenha caracteres especiais, não possui suporte para entradas via teclado. As entradas que precisam ser fornecidas serão inseridas através de parâmetros pré-definidos. 	| CSU1,CSU2, CSU3,CSU4, CSU7,CSU8, CSU9. 	|
| RIHC2 	| Deve estar visível na tela principal do sistema a velocidade do compasso e qual compasso está sendo utilizado.                                                                                            	| CSU1, CSU2,CSU4                           	|
| RIHC3 	| Deve ser utilizado “Google Material Design” para a interface.                                                                                                                                             	| Usado em toda a interface.                	|

### 3.3 Requisitos e Restrições de Interface Externa (RIEX)
| Ref.  	|                          Descrição                       	| Caso de Uso |
|-------	|----------------------------------------------------------	|---------------|
| RIEX1 	| O software do sistema deve ser integrado com as redes sociais e publicar (com a devida autorização do usuário) nelas a utilização do sistema pelo usuário.| CSU10	|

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
| RSEG1 	| Ao se conectar com as redes sociais e for ser feita alguma publicação, sempre pedir permissão. 	| CSU10|
| RSEG2 	| Pedir permissão apenas para postar no mural.        | CSU10       	|
| RSEG3 	| Não invadir dados de aplicações que estão integradas ao metrônomo.   | CSU10       	|
| RSEG4 	| Não acessar as redes sociais sem a devida autorização.       | CSU10       	|
| RSEG5 	| Não compartilhar dados com as redes integradas.              | CSU10       	|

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

![](http://postimg.org/image/skrz04i6x/)

### 4.2 Descrição de Casos de Uso

**CSU1**- Definir compasso
	Ator(es): Usuário
	Descrição: Neste caso de uso, o usuário define a divisão quantitativa de pulsos e repousos em uma composição musical.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 1.1 | Possibilitar ao usuário definir os padrões de pulsos e repousos. | Evidente |Alta  |

**CSU2**- Definir velocidade do compasso do metrônomo
	Ator(es): Usuário
	Descrição: Este caso de uso ocorre quando o usuário precisa modificar a velocidade dos batimentos do metrônomo, sendo estes medidos em BPM (batidas por minuto).
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 2.1 | Possibilitar ao usuário modificar a velocidade com que as batidas ocorrem antes de iniciar as batidas. | Evidente |Alta  |
| RFUN 2.2 | O usuário pausa os batimentos para regular o intervalo das batidas | Oculta |Média  |

**CSU3**- Definir som do compasso
	Ator(es): Usuário
	Descrição: O usuário tem a possibilidade de selecionar alguns sons pré-definidos. Estes sons estarão já no “.apk”, de forma que o usuário possa selecionar o que mais lhe agradar. 
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 3.1 | Possibilitar ao usuário selecionar uma melodia de batida para tocar em um loop na velocidade selecionada. | Evidente |Alta  |

**CSU4**- Colocar timer de funcionamento do metrônomo
	Ator(es): Usuário
	Descrição: O usuário tem a possibilidade de definir um tempo de duração das batidas.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 4.1 | Possibilitar que o usuário defina o tempo de duração das batidas, sendo este medido em minutos. | Evidente | Média |
| RFUN 4.2 | O usuário pode optar por pausar os batimentos antes do tempo pré-determinado. | Evidente | Média |

**CSU5**- Escolher figura rítmica
	Ator(es): Usuário
	Descrição: A figura rítmica é uma parte fundamental para o funcionamento de um metrônomo, sendo este o responsável por definir a duração do compasso.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 5.1 | O usuário tem a opção de selecionar uma figura  rítmica para definir o compasso. | Evidente | Alta|

**CSU6**- Visualizar informações sobre o aplicativo
	Ator(es): Usuário
	Descrição: Dentro das configurações será disponibilizado para o usuário algumas informações a respeito do sistema “DroidMetronome”. 
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 6.1 | O usuário tem a possibilidade de consultar as informações a respeito do sistema “DroidMetronome”. | Evidente | Média |

**CSU7**- Definir modo vibratório
	Ator(es): Usuário
	Descrição: O sistema contará com a possibilidade de além dos sons das batidas, o aparelho poderá vibrar de forma a acompanhar os batimentos.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 7.1 | Possibilitar que o usuário ative o modo vibratório, onde o aparelho vibrará a cada batimento. | Evidente | Baixa |

**CSU8**- Definir modo LED
	Ator(es): Usuário
	Descrição: Descrição: O sistema contará com a possibilidade de além dos sons das batidas e das vibrações do aparelho, o aparelho poderá acender e desligar a luz LED do aparelho de forma a acompanhar os batimentos.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 8.1 | Possibilitar que o usuário ative o modo LED, onde o aparelho acenderá e deligará a luz LED do aparelho a cada batimento. | Evidente | Baixa |

**CSU9**- Definir modo Auto-Lock
	Ator(es): Usuário
	Descrição: Durante a reprodução do aplicativo, o usuário tem a opção de bloquear o aplicativo para que a tela não seja bloqueada.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 9.1 | O usuário tem a possibilidade de ativar e desativar o modo Auto-Lock, no qual impede que o sistema entre em modo de descanso. | Evidente | Média|

**CSU10**- Integrar com redes sociais
	Ator(es): Usuário
	Descrição: O usuário tem a possibilidade de divulgar que está usando o sistema “DroidMetronome” para as redes sociais como Twitter, Facebook, Whattsapp entre outros.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 10.1 | O usuário pode compartilhar nas redes sociais que está utilizando o sistema “DroidMetronome”. | Evidente | Média|

**CSU11**- Reproduzir compasso
	Ator(es): Usuário
	Descrição: Neste caso de uso, inicia-se as batidas do metrônomo com as configurações selecionadas pelo usuário.
	Requisitos Funcionais:

| Ref.     |                          Descrição                       	| Categoria | Prioridade |
|-------|----------------------------------------------------------|---------------|---------------|
| RFUN 11.1 | Quando as configurações do metrônomo são definidas, o usuário inicia as batidas. | Evidente | Alta|

## 5. Requisitos Futuros (RFUT)
---------------------------------

Este espaço é reservado para o surgimento de futuros requisitos.

| Ref.|   Descrição | Caso de Uso |
|-------|------------|---------------|
|  | |   |

## 6. Referências cruzadas complementares 
---------------------------------------------

Nesta seção são colocadas algumas referências cruzadas que podem ajudar o rastreamento futuro dos requisitos. Estes mapeamentos podem ser feitos em forma de matrizes de rastreabilidade como mostram os exemplos a seguir:

|Requisitos Funcionais | Requisitos Não-Funcionais|
|---------------------|--------------------------|
|Colocar identificação do requisito funcional|Colocar a identificação do requisito não funcional vinculado|

|Requisitos Funcionais | Origem do Requisito |
|---------------------|--------------------------|
| Colocar identificação dos requisitos funcionais | Colocar a origem do requisito. Pode ser uma entrevista, um questionário, ou outra técnica qualquer de elicitação de requisito aplicada. |

|Requisitos Não-Funcionais | Origem do Requisito |
|---------------------|--------------------------|
| Colocar identificação dos requisitos não-funcionais | Colocar a origem do requisito. Pode ser uma entrevista, um questionário, ou outra técnica qualquer de elicitação de requisito aplicada. |

| Casos de Uso | Origem do Caso de Uso |
|---------------------|--------------------------|
| Colocar a identificação do requisito funcional | 
Colocar a origem do caso de uso. Pode ser uma entrevista, um questionário, ou outra técnica  qualquer de elicitação de requisito aplicada. |

## 7. Aprovação Formal 
---------------------------------------------

Por meio deste documento, confirmo que os requisitos aqui presentes abordam todas as áreas do sistema a ser desenvolvido e de requisitos futuros (sejam elas melhorias ou novas funcionalidades), de forma a desenvolver um software com qualidade e segurança. Confirmo também que este documento aborda todos os requisitos e funcionalidades de forma correta e clara ao que foi solicitado e ao que foi dito e pedido nas entrevistas, etnografias e questionários. Confirmo também que não há requisitos extras neste documento, todos os requisitos aqui citados foram requeridos e atendem à alguma funcionalidade necessária.

## 8. Bibliografia
---------------------------------------------

[1] Ronaldo Lopes de Oliveira, EOR – Modelo de Documento de Especificação de Objetivos e Requisitos de Software, Versão 2.0, abril de 2014.
Meta-Modelo usado como guia para definição do formato e conteúdo deste documento.

## 9. Anexos 
---------------------------------------------