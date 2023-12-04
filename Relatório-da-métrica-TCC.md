## Definição [#2](https://github.com/RenanGAS/Project-RF-TC-CK/issues/2)

A métrica TCC (Tight Class Cohesion) avalia o nível de coesão de uma classe numa escala de 0 a 1. Define-se que uma classe possui alta coesão quando seus atributos e métodos têm um único propósito. Espera-se que com esta característica uma classe tenha uma menor frequência de modificações, sendo fácil de se manter e reusar.

## Implementação [#3](https://github.com/RenanGAS/Project-RF-TC-CK/issues/3)

O autor da métrica (jan-gerling) implementou a primeira versão da funcionalidade e fez o pull request em [#62](https://github.com/mauricioaniche/ck/pull/62). Como entrada é esperado o código de uma classe em Java, e a saída é um valor do tipo _float_ entre 0 e 1, que represente o nível de coesão da mesma.

A coesão de uma classe é determinada de acordo com o número de conexões diretas detectadas no código. Uma conexão direta é ...

Assim o autor implementou os seguintes métodos:

- collectAccessedFields()
```java
private Set<String> collectAccessedFields(CKMethodResult method){
        Set<String> allLocalInvocations = method.getMethodInvocationsIndirectLocal().keySet();

        Set<String> allLocalFields = new HashSet<>();
        for (String invocation : allLocalInvocations){
            Set<String> currentFields = accessedFields.get(invocation);
            if(currentFields != null)
                allLocalFields.addAll(currentFields);
        }

        return allLocalFields;
    }
```

- getDirectConnections()
```java
private Set<ImmutablePair<String, String>> getDirectConnections(CKClassResult result){
        for (CKMethodResult method : result.getMethods()){
            accessedFields.put(method.getMethodName(), method.getFieldsAccessed());
        }

        HashMap<String, Set<String>> allAccessedFields = new HashMap<>();
        for (CKMethodResult method : result.getVisibleMethods()){
            Set<String> allLocalFields = collectAccessedFields(method);
            allLocalFields.addAll(method.getFieldsAccessed());
            allAccessedFields.put(method.getMethodName(), allLocalFields);
        }

        Set<ImmutablePair<String, String>> directConnections = new HashSet<>();
        for(String firstKey : allAccessedFields.keySet()){
            for(String secondKey : allAccessedFields.keySet()){
                Set<String> accessedFieldsFirst = Sets.newHashSet(allAccessedFields.get(firstKey));
                Set<String> accessedFieldsSecond = allAccessedFields.get(secondKey);
                accessedFieldsFirst.retainAll(accessedFieldsSecond);
                if(!firstKey.equals(secondKey) && accessedFieldsFirst.size() > 0){
                    directConnections.add(new ImmutablePair<String, String>(firstKey, secondKey));
                }
            }
        }
        return directConnections;
    }
```

O nível de coesão é determinado pelo número de conexões diretas, obtido pelo tamanho da tabela em **getDirectConnections()**, dividido pelo número máximo de conexões possíveis. Quanto mais próximo de 1, tem-se que a maior parte dos métodos estão interligados, formando um grafo conexo (com os métodos representando os nós, e as conexões diretas, as arestas). Determina-se então que a classe realiza um conjunto de ações em prol de um único propósito, apresentando uma alta coesão.

Há casos de teste em [ClassCohesion](https://github.com/jan-gerling/ck/tree/master/fixtures/ClassCohesion) utilizados em [TightClassCohesionTest](https://github.com/jan-gerling/ck/blob/master/src/test/java/com/github/mauricioaniche/ck/TightClassCohesionTest.java), para validação da implementação. 

## Problemas e correções [#3](https://github.com/RenanGAS/Project-RF-TC-CK/issues/3)

Explicar problemas na primeira versão e como foram consertadas

## Testes e correções [#4](https://github.com/RenanGAS/Project-RF-TC-CK/issues/4)

Ver issue [#100](https://github.com/mauricioaniche/ck/issues/100)

## Integração das correções [#5](https://github.com/RenanGAS/Project-RF-TC-CK/issues/5)

## Casos de teste [#6](https://github.com/RenanGAS/Project-RF-TC-CK/issues/6)

## Refatoração [#7](https://github.com/RenanGAS/Project-RF-TC-CK/issues/7)