<!--Documento de casos de testes versão em Markdown-->
Documento de Procedimentos (Diagrama de Classes)
===================

Índice Analítico
----------------

* 1. [Identificação do Documento](#1-identificação-do-documento)
* 2. [Procedimentos](#2-procedimentos)

Documento de procedimentos
--------------------------------------

## 1. Identificação do Documento


| Artefato Avaliado   | Nome do Responsável   |
|---------------------|-------------------------|
| Diagrama de classe  | Gabriela Aimée Guimarães e Hiago Augusto Koziel Rahmig |

## 2. Relátório dos Procedimentos

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
|  ☑ Estilo arquitetural representado no diagrama é o MVC | Aprovado | - |
|  ☑ Os relacionamentos entre as classes estão coerentes | Reprovado | Nos casos de composição (relação entre as classes MainActivity e a Executer, entre as classes Executer e Compasso, entre as classes FrontConversor e Compasso), a representação gráfica está incorreta |
|  ☑ A distribuição das classes dos pacotes estão corretas | Aprovado | - |
|  ☑ As representações estão seguindo as regras da UML | Aprovado | O diagrama está utilizando UML mas alguns relacionamentos estão invertidos |
|  ☑ As classes específicas do Android estão sendo representadas | Aprovado | - |
|  ☑ As classes estão com alta coesão (cada classe possui responsabilidade única, possuindo uma única responsabilidade, executá-las de maneira satisfatória e não assumir responsabilidades que não são suas) e coerência | Aprovado | Entretanto as classes compasso e excuter podem se tornar mais coesas melhorando a funcionalidade do código |
|  ☑ As classes possuem um baixo acoplamento (o quanto uma classe depende de outra para funcionar) | Aprovado | Entretanto a classe compasso pode se tornar menos acoplada com o uso de interface ao invés de heranças |