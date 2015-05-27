<!--- O título da página deve ser no seguinte formato:

Relatório de Resultados (EOR)
-->

Índice Analítico
----------------

* 1. [Stakeholders destinados](#1-stakeholders-destinados)
* 2. [Resultados Detalhados de Artefatos](#2-resultados-detalhados-de-artefatos)
* 3. [Comentários adicionais](#3-comentários-adicionais)

Relatório de Resultados (EOR)
----------------

##1. Stakeholders destinados

| Nome | Função |
|------|--------|
| *Julianny Alves* | *Arquiteta de Software*|
| *Hiago Koziel* | *Gerente de Requisitos*|

##2. Resultados Detalhados de Artefatos

| Procedimentos | Resultado | Comentário |
|-------------|-----------|------------|
| Os casos de uso implementados na sprint estão de acordo com os definidos no EOR | Aprovado |--
| Os casos de uso definidos no EOR não estão ambíguos | Aprovado |--
| Os casos de uso definidos no EOR não estão contraditórios | Aprovado |--
| Não há nomeação distinta de termos com significados semelhantes | Reprovado |Eliminar múltiplas referências quando se trata do mesmo caso de uso(EOR, diagrama de casos de uso e Plano de Projeto).
| A matriz de rastreabilidade está de acordo com os casos definidos no EOR | Reprovado | Rastreabilidade parcialmente implementada.
| O documento de EOR está de acordo com a formatação padrão dos documentos | Aprovado|--
| Os atalhos no índice do documento estão apontando para os tópicos corretos | Aprovado |--
|  A rastreabilidade entre os requisitos funcionais X requisitos não funcionais estão definidos | Aprovado | ---
|  A rastreabilidade entre os requisitos funcionais X requisitos funcionais estão definidos | Reprovado | No foi feita a rastreabilidade entre requisitos funcionais vs requisitos funcionais
| Abreviações no EOR estão coerentes com seus respectivos significados completos | Aprovado | ---
| A estruturação do documento permite uma boa legibilidade | Reprovado | Estruturação incorreta 

## 3. Comentários adicionais

* Na subseção do EOR [1.4 Definição de Siglas e Nomenclaturas](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Objetivos-e-Requisitos-(EOR)#14-defini%C3%A7%C3%A3o-de-siglas-e-nomenclaturas) deverá ser estruturado em forma de tópicos para maior legibilidade.

* Na subseção [Requisitos e restrições de interface externa](https://github.com/gabrielaimeeg/DroidMetronome/wiki/Documento-de-Especifica%C3%A7%C3%A3o-de-Objetivos-e-Requisitos-(EOR)#33-requisitos-e-restri%C3%A7%C3%B5es-de-interface-externa-riex), em RIEX1, há inconsistência na descrição deste requisito pelo fato de não haver uma autorização prévia do usuário na aplicação, pois segundo o fornecedor de requisitos e também gerente de configuração *Gustavo Moraes*, o envio de informações a uma rede social será por meio de pipes, logo a rede social deverá ser logada no aparelho previamente. Caso o requisito esteja certo, deverá ter verificação de autenticidade na aplicação.