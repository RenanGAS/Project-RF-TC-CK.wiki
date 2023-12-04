## Definição [#2](https://github.com/RenanGAS/Project-RF-TC-CK/issues/2)

A métrica RFC (Response For a Class) avalia a quantidade possível de métodos chamados em resposta a uma mensagem recebida pela classe. Ela tem base nos pontos de vista que:
1) Se muitos métodos podem ser invocados em resposta a uma mensagem, o teste e o debug da classe se torna mais complicado e necessita de um entendimento maior da classe
2) Quanto maior a quantidade de métodos que podem ser invocados por uma classe, maior a complexidade da classe
3) Um caso de pior cenário para possíveis respostas pode ajudar na alocação do tempo determinado para teste da classe

## Implementação [#3](https://github.com/RenanGAS/Project-RF-TC-CK/issues/3)

No artigo original de [CK](https://dl.acm.org/doi/10.1145/117954.117970), se define RFC como:
RFC = |RS|, onde RS é a união de um conjunto de métodos chamadados pelos métodos da classe, e de um conjunto dos métodos da classe.
Na implementação do CK, são contadas as invocações de métodos, e as invocações de métodos da superclasse. A alteração proposta permite a contagem de expressões "Method References", que são uma feature similar a funções lambda introduzidas no Java 8

## Problemas e correções [#3](https://github.com/RenanGAS/Project-RF-TC-CK/issues/3)

Por métodos do tipo "Method Reference" não estarem sendo contados, pode-se argumentar que a medida RFC implementada não reflete a verdadeira contagem de métodos que podem ser invocados como resposta, e por tanto, foi proposta a alteração.

A alteração foi primeiramente proposta com problemas que levaram ela a não ser aceita, [nesse](https://github.com/mauricioaniche/ck/pull/56) pull request, onde também foi proposto a mudança para a versão de Junit 5. Nela haviam sido mudados os fins de linha de LF para CRLF de todos os arquivos,  e por ser propostas duas mudanças em um pull request foi rejeitado de forma que foi sugerido a abertura de outros.

Após isso, foi realizado [um pull request](https://github.com/mauricioaniche/ck/pull/57) para a atualização do Junit, onde com uma alteração no POM.xml ele foi aceito.

Também foi realizado [um pull request](https://github.com/mauricioaniche/ck/pull/58) com a contagem do novo tipo de método, onde entre o período que ele havia primeiro proposto e o do pull request havia sido feita uma refatoração no arquivo. Após adequar seu código a refatoração, e remover alguns bad smells, ele não conseguiu fazer esse método funcionar, e abandonou o pull request.

## Testes e correções [#4](https://github.com/RenanGAS/Project-RF-TC-CK/issues/4)


## Integração das correções [#5](https://github.com/RenanGAS/Project-RF-TC-CK/issues/5)


## Casos de teste [#6](https://github.com/RenanGAS/Project-RF-TC-CK/issues/6)


## Refatoração [#7](https://github.com/RenanGAS/Project-RF-TC-CK/issues/7)