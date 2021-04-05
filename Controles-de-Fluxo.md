Um aspecto essencial de um programa é a tomada de decisão, a escolha de realizar, ou não, um processamento baseado em alguma condição apresentada, isso inclui instruções condicionais e laços.

### Instruções Condicionais
A linguagem Flor implementa duas instruções condicionais para execução de operações baseada em uma condição, são elas o `se_entao_senao` e a `expressão condicional`.

#### se_entao_senao

```flor
// Se então senao
se 5 > 10 entao
  escrever("5 maior que 10")
senao
  escrever("5 menor ou igual a 10")
fim
// Ex.: 5 menor ou igual a 10

boletim_escolar = { "Ana": 10, "Mauricio": 9, "Alice": 9.5, "João": 8 }
estudante = "Sandra"
se boletim_escolar.possui(estudante) entao
  escrever(boletim_escolar[estudante])
senao
  escrever("A nota da(o) " + estudante + " não está no sistema")
fim
```

A instrução `se_entao_senao` executa determinado bloco de código caso a condição seja avaliada como verdadeira senão executa outro bloco de código. Para montar a instrução é necessário iniciar com a palavra-chave `se` e logo em seguida escrever a expressão que será avaliada como `verdadeira` ou `falso`, então o bloco de código pode ser escrito precedido da palavra-chave `entao`. Caso a condição seja avaliada como `falso`, um bloco de código pode ser escrito para tratar o caso, basta escreve-lo após a palavra-chave `senao`. Por fim, encerra-se a instrução com a palavra-chave `fim`

> OBS.: O bloco `senao` não é obrigatório
> ```flor
> se 5 > 10 entao
>   escrever("5 maior que 10")
> fim
> ```

Para a instrução `se_entao_senao`, além da condição principal, é possível adicionar outros blocos para testar sua execução caso a anterior não tenha sido avaliada como `verdadeiro`. Para isso utiliza-se a palavra-chave `senao_se` seguido da condição e a palavra-chave `entao`:

```flor
numero = 5
se numero > 10 entao
  escrever(numero + " maior que 10")
senao_se numero igual a 10 entao
  escrever(numero + " igual a 10")
senao
  escrever(numero + " menor que 10")
fim
```

#### Expressão Condicional

A `instrução condicional` retorna uma expressão avaliada a condição para que essa possa ser usada por outra instrução como uma atribuição de variável, operação aritmética, entre outros.

```flor
x = se 5 > 10 entao 2 senao 3
escrever(x)  // Ex.: 3
```

É uma alternativa menos verbosa para casos em que as condições visam apenas retornar expressões.

```flor
estudante = "Sandra"
nota = nulo
se boletim_escolar.possui(estudante) entao
  nota = boletim_escolar[estudante]
senao
  nota = 0
fim
escrever(estudante + " - Nota: " + nota)  // Ex.: Sandra - Nota: 0

nota = se boletim_escolar.possui(estudante) entao boletim_escolar[estudante] senao 0
escrever(estudante + " - Nota: " + nota)  // Ex.: Sandra - Nota: 0
```

Observe acima que utilizando a `expressão condicional` torna-se mais simples atribuir o valor para variável _nota_. Utilizando a instrução `se_entao_senao`, é necessário declarar a variável nota inicialmente e então codificar duas instruções de atribuição a variável, já com a `instrução condicional`, em uma única linha, é possível testar a condição e então retornar um valor que de imediato pode ser atribuído a variável _nota_. A sintaxe da `instrução condicional` é muito simples, inicia-se com a palavra-chave `se` seguida da condição a ser testada então a palavra-chave `entao` define o valor a ser retornado caso a condição seja verdadeira e a palavra-chave `senao` define o valor a ser retornado caso a condição seja falsa.

> OBS.: A expressão seguida da palavra-chave `senao` é opcional. Caso a `expressão condicional` esteja sendo utilizada para atribuição em uma variável já existente e a condição seja avaliada como falsa, a variável permanece com o mesmo valor, caso contrário, é retornado `nulo`.

> ```flor
> nota = 8
> situacao = "aprovado"
> situacao = se nota < 7 entao "reprovado"
> escrever(situacao)                       // Ex.: aprovado
> 
> escrever(se nota < 7 entao "reprovado")  // Ex.: nulo
> ```

### Estruturas de repetição (Laços)

A linguagem Flor também implementa algumas estruturas de repetição, conhecidas como laços. Com os laços é possível repetir a execução de determinado bloco de código múltiplas vezes enquanto uma determinada condição é avaliada como verdadeira. As instruções de laço disponíveis em Flor são o `enquanto`, `faca_enquanto` e o `para_cada`

#### enquanto

O laço `enquanto` é muito simples, ele executa determinado bloco de código sempre que a condição dele seja avaliada como verdadeira. Uma vez testada a condição escrita após a palavra-chave `enquanto`, caso essa condição seja satisfeita, o bloco de código é executado e após finalizada sua execução, a instrução `enquanto` volta a avaliar sua condição, e caso permaneça verdadeira o bloco de código é executado novamente e esse fluxo se repetirá até que a condição do `enquanto` seja avaliada como falsa. Uma vez avaliada a condição com falsa, o bloco de não é executado e programa segue seu fluxo.

```flor
x = 0
enquanto x < 10 faca
  x = x + 1
  escrever(x)
fim
// Ex.: 1 2 3 4 5 6 7 8 9 10 
```

Observe acima que o bloco de código delimitado pelas palavras-chave `faca` e `fim` é executado até a expressão codificada após a palavra-chave `enquanto` seja avaliada como falsa, escrevendo o valor da variável _x_, enquanto esta seja menor que 10.

> OBS.: No caso acima, o valor a ser testado é incrementado a cada iteração dentro do bloco de código do `enquanto` para que o laço seja finalizado quando esse seja 10. Atenção ao adicionar expressões que possam ser sempre avaliadas como verdadeiras, pois seu programa pode ficar preso em um laço infinito.

#### faca_enquanto

O laço `faca_enquanto` funciona de maneira bem similar ao laço `enquanto`, porém diferente deste que testa sua condição no início do bloco, a condição no `faca_enquanto` só e testada no final da execução do bloco, o que provoca o fato que o bloco de código sempre é executado uma primeira vez.

```flor
x = 0
faca
  escrever(x)
  x = x - 1
enquanto x > 0
fim
// Ex.: 0
```

A sintaxe também é similar, com a diferença que a instrução começa com a palavra-chave `faca` seguida do bloco de código que tem seu fim delimitado com a palavra-chave `enquanto` seguido da condição seguido da palavra-chave `fim`

#### para_cada

A instrução `para_cada` permite iterar em uma lista executando determinado bloco de código, ou seja, para cada elemento contido na lista, um bloco de código será executado com um argumento: o elemento que está sendo acessado naquele momento. Vejamos um exemplo:

```flor
frutas = ["maçã", "banana", "abacaxi"]
para cada fruta de frutas faca
  escrever(fruta)
fim
// Ex.: maçã banana abacaxi
```

Observe acima, o bloco de código é executado para cada elemento da lista _frutas_ e o elemento acessado na iteração é associado a variável da instrução _fruta_. Dessa forma, o bloco é executado várias vezes de acordo com o número de elementos da lista, e para cada execução, o valor acessado na iteração é atribuído a uma variável definida logo após as palavras-chave `para cada` que determinam o início da instrução e como em instruções apresentadas anteriormente, o bloco de código é delimitado pelas palavras-chave `faca` e `fim`.

Veja alguns outros exemplos:

```flor
boletim_escolar = { "Ana": 10, "Mauricio": 9 }
para cada boletim de boletim_escolar.pares() faca
  escrever(boletim)
fim
// Ex.: { "chave": "Ana", "valor": 10 } { "chave": "Mauricio", "valor": 9 }

para cada i de Lista.serie(1, 10) faca
  escrever(i)
fim
// Ex.: 1 2 3 4 5 6 7 8 9 10
```
