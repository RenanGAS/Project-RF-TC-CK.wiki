## Definição [#2](https://github.com/RenanGAS/Project-RF-TC-CK/issues/2)

A métrica TCC (Tight Class Cohesion) avalia o nível de coesão de uma classe numa escala de 0 a 1. Define-se que uma classe possui alta coesão quando seus atributos e métodos têm um único propósito. Espera-se que com esta característica uma classe tenha uma menor frequência de modificações, sendo fácil de se manter e reusar.

## Implementação [#3](https://github.com/RenanGAS/Project-RF-TC-CK/issues/3)

O autor da métrica (jan-gerling) implementou a primeira versão da funcionalidade e fez o pull request em [#62](https://github.com/mauricioaniche/ck/pull/62). Como entrada é esperado o código de uma classe em Java, e a saída é um valor do tipo _float_ entre 0 e 1, que represente o nível de coesão da mesma.

A coesão de uma classe é determinada de acordo com o número de conexões diretas detectadas no código. Dois métodos estão conectados diretamente se:

- 1: Acessam uma mesma variável local na classe
- 2: Suas árvores de invocação local também acessam uma mesma variável local na classe

Assim o autor implementou o seguinte código:

- Para obter o conjunto de pares de métodos diretamente conectados:

```java
private HashMap<String, Set<String>> accessedFields = new HashMap<>();

// CKClassResult: Informações da classe alvo
private Set<ImmutablePair<String, String>> getDirectConnections(CKClassResult result){
    for (CKMethodResult method : result.getMethods()){
        // accessedFields: Tabela hash com o nome de todos os métodos (privados e públicos) e o conjunto de variáveis que acessam
        accessedFields.put(method.getMethodName(), method.getFieldsAccessed());
    }

    HashMap<String, Set<String>> allAccessedFields = new HashMap<>();
    for (CKMethodResult method : result.getVisibleMethods()){
        // collectAccessedFields: Método definido em sequência. Retorna as variáveis acessadas localmente na árvore de invocação do método
        Set<String> allLocalFields = collectAccessedFields(method);
        // Adiciona variáveis acessadas localmente pelo método
        allLocalFields.addAll(method.getFieldsAccessed());
        // allAccessedFields: Conjunto com as variáveis locais acessadas pelo método e por sua árvore de invocação
        allAccessedFields.put(method.getMethodName(), allLocalFields);
    }

    Set<ImmutablePair<String, String>> directConnections = new HashSet<>();
    // Percorre todas combinações de métodos possíveis
    for(String firstKey : allAccessedFields.keySet()){
        for(String secondKey : allAccessedFields.keySet()){
            Set<String> accessedFieldsFirst = Sets.newHashSet(allAccessedFields.get(firstKey));
            Set<String> accessedFieldsSecond = allAccessedFields.get(secondKey);
            // Mantém em accessedFieldsFirst todas variáveis em comum com accessedFieldsSecond
            accessedFieldsFirst.retainAll(accessedFieldsSecond);
            // Se os métodos são difrentes e apresentam variáveis em comum, então estão diretamente conectados
            if(!firstKey.equals(secondKey) && accessedFieldsFirst.size() > 0){
                directConnections.add(new ImmutablePair<String, String>(firstKey, secondKey));
            }
        }
    }

    // Conjunto de pares de métodos diretamente conectados
    return directConnections;
}

private Set<String> collectAccessedFields(CKMethodResult method){
    Set<String> allLocalInvocations = method.getMethodInvocationsIndirectLocal().keySet();

    Set<String> allLocalFields = new HashSet<>();
    for (String invocation : allLocalInvocations){
        // accessedFields: Definido em getDirectConnections()
        Set<String> currentFields = accessedFields.get(invocation);
        if(currentFields != null)
            allLocalFields.addAll(currentFields);
        }

    return allLocalFields;
}
```

- Para o cálculo do nível de coesão:

```java
public void setResult(CKClassResult result) {
        // Se a classe não possui métodos públicos, o TCC não pode ser calculado. O nível de coesão é definido para -1
        if(result.getVisibleMethods().size() < 1){
            result.setTightClassCohesion(-1);
            result.setLooseClassCohesion(-1);
        } else {
            // Número máximo de conexões diretas: (N * (N -1))
            float np = result.getVisibleMethods().size() * (result.getVisibleMethods().size() - 1);

            Set<ImmutablePair<String, String>> directConnections = getDirectConnections(result);

            // Nível de coesão: resultado da divisão do número de conexões diretas pelo número máximo de conexões diretas possíveis
            result.setTightClassCohesion(directConnections.size() / np);

        // [..]
        }
    }
```

Do resultado do nível de coesão da classe, temos que quanto mais próximo de 1, maior a quantidade de métodos interligados, formando um grafo conexo (cada nó sendo um método, e as arestas, as conexões diretas). Conclui-se disto que a classe realiza um conjunto de ações em prol de um único propósito (pelos métodos apresentarem uma boa correlação), apresentando uma alta coesão.

Há casos de teste em [ClassCohesion](https://github.com/jan-gerling/ck/tree/master/fixtures/ClassCohesion) utilizados em [TightClassCohesionTest](https://github.com/jan-gerling/ck/blob/master/src/test/java/com/github/mauricioaniche/ck/TightClassCohesionTest.java) para validação da implementação. 

## Problemas e correções [#3](https://github.com/RenanGAS/Project-RF-TC-CK/issues/3)

Na primeira versão da funcionalidade foram encontrados alguns problemas pelo revisor do pull request:

- Divisão por zero
- Métodos _default_ não sendo considerados métodos visíveis
- Potenciais melhorias na documentação

Sobre a divisão por zero, o autor fez as seguintes modificações:

```java
- MethodInvocationsLocal methodInvocationsLocal = new MethodInvocationsLocal();
- methodInvocationsLocal.extractInvocations(result);
+ if(result.getVisibleMethods().size() < 1){
+     result.setTightClassCohesion(-1);
+     result.setLooseClassCohesion(-1);
+ } else {
+     MethodInvocationsLocal methodInvocationsLocal = new MethodInvocationsLocal();
+     methodInvocationsLocal.extractInvocations(result);
+ }
```

Observa-se que se a quantidade de métodos visíveis é igual a um, ainda ocorre o problema de divisão por zero. Na próxima etapa será feito o teste deste caso.

Para identificar métodos _default_ como visíveis, o autor modificou a condição da definição da variável _isVisible_:

```java
- this.isVisible = Modifier.isPublic(modifiers) || Modifier.isProtected(modifiers);
+ this.isVisible = !Modifier.isPrivate(modifiers);
```

## Testes e correções [#4](https://github.com/RenanGAS/Project-RF-TC-CK/issues/4)

Foram realizados os seguintes testes:

- Classe com apenas um método visível
- Execução do CK com a opção de métricas de variáveis e campos desabilitada ([Issue #100](https://github.com/mauricioaniche/ck/issues/100))

Para o primeiro problema em que poderia ocorrer uma divisão por zero mesmo com as modificações do autor, criou-se a seguinte classe e caso de teste:

```java
package ClassCohesion;

class OneVisibleMethod {
	private static int a = 10;

	public void m1() { a = 10; }

	private static void m2() { a = 20; }
}
```

```java
@Test
public void negativeCohesion() {
    CKClassResult ckClass = report.get("ClassCohesion.OneVisibleMethod");
    assertEquals(-1, ckClass.getTightClassCohesion(),0.0000001);
}
```

Como resultado o caso de teste falhou, atribuindo à classe o valor Nan (_Not a number_). Observou-se também que a classe interna _Complex2_ do caso de teste _Simple1_ resultava no mesmo valor. Para correção, foi feita a modificação da condição de erro em _setResult_:

```java
- if(result.getVisibleMethods().size() < 1){
+ if(result.getVisibleMethods().size() < 2){
```

Em [#100](https://github.com/mauricioaniche/ck/issues/100) é reportado um _bug_ em que as métricas TCC e LCC resultam apenas nos valores 1, 0 e Nan quando a opção de execução _<variables and fields metrics? True|False>_ é configurada para False. Para o teste, executou-se o programa com o comando `java -jar ck-0.7.1-SNAPSHOT-jar-with-dependencies.jar /path/to/project true 0 False /path/to/outputFiles`.

Como resultado, confirmou-se o erro reportado na _issue_.

## Integração das correções [#5](https://github.com/RenanGAS/Project-RF-TC-CK/issues/5)

## Casos de teste [#6](https://github.com/RenanGAS/Project-RF-TC-CK/issues/6)

## Refatoração [#7](https://github.com/RenanGAS/Project-RF-TC-CK/issues/7)