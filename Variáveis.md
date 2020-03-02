As _variáveis_ associam um identificador com um valor qualquer que pode ser alterado durante a execução do programa.

```flor
nome_da_linguagem = "Flor"
```

No exemplo acima, o texto _"Flor"_ é atribuído ao identificador _nome_da_linguagem_. Como visto anteriormente na seção de [Visão Geral](), as variáveis representam um endereço na memória do computador, um endereço que pode ser acessado por um identificador, no caso _nome_da_linguagem_, e nesse endereço pode ser "inserido" ou "lido" valores como textos, números entre outros, no caso _"Flor"_.

```flor
nome_da_linguagem = "Flor"            // nome_da_linguagem: "Flor"
outra_variavel = nome_da_linguagem    // outra_variavel: "Flor"
```

O código acima atribui o texto _"Flor"_ à variável _nome_da_linguagem_, em seguida, é criada outra variável chamada _outra_variavel_ e a esta é atribuída a variável _nome_da_linguagem_, agora as duas variáveis possui como conteúdo o texto _"Flor"_, pois nessa atribuição: `outra_variavel = nome_da_linguagem`, o conteúdo da variável da direita é atribuído à variável da esquerda.

Vejamos este código:
```flor
nome_da_linguagem = "Flor"            // nome_da_linguagem: "Flor"
outra_variavel = nome_da_linguagem    // outra_variavel: "Flor"
nome_da_linguagem = "javascript"      // nome_da_linguagem: "javascript"
```
Acima, na terceira linha, está sendo atribuída outro texto à variável _nome_da_linguagem_ e partir desse momento, esta variável possui o texto _"javascript"_ e a variável _outra_variavel_ permanece com o texto anterior pois o conteúdo dela não foi alterado.

Outros exemplos do uso de variáveis:

```flor
oito = 8
dois = 2
resultado = oito + dois    // resultado: 10
```

```flor
numero = 8
numero = numero + 2       // numero: 10
```

```flor
lista = [1, 2, 3, 4, 5]
primeiro = lista[0]       // primeiro: 1
```
> Obs: Veremos listas mais a frente

Mais exemplos:
```flor
texto = "Olá!"
numero = 10
booleano = verdadeiro ou falso
o_nada = nulo
lista = [1, 2, 3, 4, 5]
dicionario = { "DEZ": 10, "ONZE": 11 }
aritmetica = (5 + 10) * 2
duplicar_f = (x) := x * 2
dois_duplicado = duplicar_f(x: 2)
```
> Obs: Não se preocupe em entender tudo agora, todos esses casos serão abordados mais adiante.