Um aspecto essencial de um programa é a tomada de decisão, a escolha de realizar, ou não, um processamento baseado em alguma condição apresentada, isso inclui instruções condicionais e laços.

### Instruções Condicionais
A linguagem Flor implementa duas instruções condicionais para execução de operações baseada em uma condição, são elas o `se_entao_senao` e a `expressão condicional`.

#### Se Então Senão - `se_entao_senao`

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