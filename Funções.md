Em Flor podem ser declaradas funções (subrotinas) e estas atuam como um tipo de dado que pode ser uma expressão ou um bloco de código que pode ser definido e atribuído a uma variável para ser usada múltiplas vezes durante a execução do programa. Em flor existem duas maneiras de declarar funções, uma `em linha` e outra `em bloco`.

### Declaração de funções `em linha`

```flor
f = (x) := 2*x + 5
y = f(x: 10)
escrever("Resultado: " + y) // Ex.: Resultado: 25
```

O código acima exibe a declaração de uma função `em linha` e sua execução. A função `em linha` é definida com uma única expressão que é retornada em sua execução, ideal para definição de expressões algébricas. A função é definida semelhante a uma função matemática, o que ajuda na associação do programador da função matemática a função na programação. A execução é feita a partir da variável no qual a função foi atribuída, podendo especificar o argumento para tornar o código mais legível facilitando o entendimento do que está sendo implementado.

A sintaxe para a declaração de uma função `em linha` é bastante simples, inicia-se com a definição dos argumentos da função entre parênteses, podendo conter vários argumentos assim como nenhum, seguido do operador `:=` e por fim uma expressão que pode ser uma expressão algébrica, uma comparação entre valores, uma chamada de função entre outros, contanto que a expressão retorne algum valor. Estruturas de controle como `se_entao_senao` ou laços como o `enquanto` não são expressões que computam valores, logo não são permitidos na definição de uma função `em linha`.

> Note que foi escolhido para definição de funções `em linha` o operador `:=` para que não haja confusão com o operador de atribuição de variáveis `=`, assim como para não haver confusão com o operador de comparação `==`.
> ```flor
> variavel = 10
> comparacao = 10 == 10
> funcao_em_linha = () := "Olá"
> ```

### Declarações de funções `em bloco`

```flor
dobrar_e_elevar = funcao (x)
  y = 2*x
  retornar y * y
fim
y = dobrar_e_elevar(x: 5)
escrever("Resultado: " + y) // Ex.: Resultado: 100
```

A função `em bloco` é usada para definir um procedimento mais complexo, com múltiplas instruções e com o uso opcional da cláusula `retornar` para que um valor possa ser devolvido. Da mesma forma que a função `em linha`, a função `em bloco` pode ser definida e atribuída a uma variável para ser chamada durante toda a execução do programa.

A sintaxe para a declaração de uma função `em bloco` inicia com a palavra-chave `funcao` seguida pelo argumentos da função definidos entre os parênteses. Após o argumentos o corpo da função pode ser escrito com várias instruções e a palavra-chave `fim` indicará o final da função. Como mencionado anteriormente, dentro do bloco de uma função `em bloco` pode ser utilizada a cláusula de retorno para retornar algum valor, para fazer isso basta utilizar a palavra-chave `retornar` seguida da expressão a ser retornada, encerrando naquele ponto a execução da função. Caso a expressão de retorno seja omitida e somente for utilizada a palavra-chave `retornar` a função retornará `nulo`.

### Executando funções

Para se executar uma função definida e atribuída a uma variável, basta usar o nome da variável passando os argumentos da função entre parênteses. Uma vez executada a função, esta pode retornar algum valor, podendo ser utilizada para armazenar em uma variável ou utilizá-la como valor em outra função com a função global da linguagem `escrever` que recebe um argumento e exibe no terminal de execução do programa.

```flor
dobrar = (x) := 2*x
numero_dobrado = dobrar(x: 5)  // Ex.: numero_dobrado = 10
escrever(dobrar(y: 10))        // Ex.: 20
escrever(dobrar(15))           // Ex.: 30
```

Observe que ao executar uma função uma palavra pode ser associada ao valor do argumento, essa palavra é opcional e pode ser definida como qualquer identificador que não seja reservado, ou seja, além de não ser obrigatório o uso da palavra, a palavra em si não tem obrigação de possuir o mesmo identificador do argumento na declaração da função. Essa funcionalidade existe hoje para ajudar na leitura do código, ela não influi na execução do código, é apenas um recurso que o programado pode utilizar para deixar a leitura do código mais clara.

```flor
calcular_imc = (altura, peso) := num(peso) / (num(altura) * num(altura))
imc = calcular_imc(altura: "1.60", peso: "50")
escrever(imc)  // Ex.: 19.531249999999996
```

> `num` é uma função global para conversão de um valor em um `numero`. Mais desses recursos são abordados na seção [Biblioteca Padrão]()

### Programação Funcional

A linguagem Flor é [multiparadigma](https://pt.wikipedia.org/wiki/Linguagem_de_programa%C3%A7%C3%A3o_multiparadigma), isto significa que ela possui funcionalidades que permite que o programador aborde diferentes maneiras para estruturação e execução de seu programa. A maneira que funções são implementadas em Flor permite a aplicação de um paradigma muito utilizado desde o início da programação até os dias de hoje, o paradigma `funcional`. Como em Flor uma função representa um valor no código, é muito simples aplicar conceitos funcionais como funções de `primeira classe` e de `primeira ordem` que nos permitem passar funções como argumento para outras funções ou receber como resultado dessas.

```flor
lista = [1,2,3,4,5]
escrever(lista.mapear((x) := 2*x)) // Ex.: [2,4,6,8,10]

obter_multiplicacao = funcao (n)
  retornar (x) := x*n
fim

dobrar = obter_multiplicacao(por: 2)
triplicar = obter_multiplicacao(por: 3)

escrever(dobrar(x: 5))    // Ex.: 10
escrever(triplicar(x: 5)) // Ex.: 15
```

O código acima exemplifica como uma função pode ser passada como argumento ou retornada de outra função. No primeiro exemplo, uma função `em linha` é passada como argumento para função interna `mapear` da lista, esta aplica essa função para cada elemento da lista e retorna uma lista com os elementos alterados. No segundo exemplo, é definida a função `obter_multiplicacao` que retorna uma função que multiplica o argumento que essa recebe pelo parâmetro que a função retornada possui, logo é possível construir as funções `dobrar` e `triplicar` apenas passando os argumentos 2 e 3 respectivamente para a função `obter_multiplicacao`.
