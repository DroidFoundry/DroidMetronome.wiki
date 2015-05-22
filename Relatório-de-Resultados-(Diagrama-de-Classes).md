<!--- O título da página deve ser no seguinte formato:

Relatório de Resultados ([nome do artefato])
-->

Índice Analítico
----------------

* 1. [Stakeholders destinados](#1-stakeholders-destinados)
* 2. [Resultados Detalhados de Artefatos](#2-resultados-detalhados-de-artefatos)
* 3. [Comentários adicionais](#3-comentários-adicionais)

Relatório de Resultados (Diagrama de Classes)
----------------

## 1. Stakeholders destinados

| Nome | Função |
|------|--------|
| Julianny Alves | Arquiteta de Software |

## 2. Resultados Detalhados de Artefatos

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
|  ☑ Estilo arquitetural representado no diagrama é o MVC | Aprovado | - |
|  ☑ Os relacionamentos entre as classes estão coerentes | Reprovado | Nos casos de composição (relação entre as classes MainActivity e a Executer, entre as classes Executer e Compasso, entre as classes FrontConversor e Compasso), a representação gráfica está incorreta |
|  ☑ A distribuição das classes dos pacotes estão corretas | Aprovado | - |
|  ☑ As representações estão seguindo as regras da UML | Aprovado | O diagrama está utilizando UML mas alguns relacionamentos estão invertidos |
|  ☑ As classes específicas do Android estão sendo representadas | Aprovado | - |
|  ☑ As classes estão com alta coesão (cada classe possui responsabilidade única, possuindo uma única responsabilidade, executá-las de maneira satisfatória e não assumir responsabilidades que não são suas) e coerência | Aprovado | Entretanto as classes compasso e excuter podem se tornar mais coesas melhorando a funcionalidade do código |
|  ☑ As classes possuem um baixo acoplamento (o quanto uma classe depende de outra para funcionar) | Aprovado | Entretanto a classe compasso pode se tornar menos acoplada com o uso de interface ao invés de heranças |
|  ☑ A cardinalidade das classes estão corretas. | Aprovado | -- |

## 3. Comentários adicionais
Sem comentários.