Os programas operam com diversos tipos de dados para poder implementar as mais variadas funções, fazer um cálculo matemático com determinados _números_, analisar um _texto_ escrito pelo usuário ou tratar uma opção de _Sim_ ou _Não_ selecionada no seu aplicativo.

<br />

_Veremos agora os tipos básicos de dados que a linguagem Flor opera._


### Texto
> _String_

Um dos tipos mais importantes _(todos são :P)_, conhecido no mundo inglês da computação como _string_, o tipo _texto_ aceita qualquer letra, palavra, frase ou texto escrito entre aspas duplas ("").

```flor
texto = "Este dado é do tipo texto!"
```
> Ei! Mas se eu quiser que dentro do meu texto tem aspas duplas? Cuidado, veja:

```flor
texto_com_aspas_errado = "Este dado é do "tipo" texto!"
texto_com_aspas_correto = "Este dado é do \"tipo\" texto!"
```

Para o programa reconhecer um texto é necessário que ele esteja entre aspas, no exemplo acima, na primeira atribuição o código dará erro pois ao encontrar as primeiras aspas, assim que encontrar as segundas aspas ele lerá aquilo como um texto: _"Este dado é do "_, e o há a seguir ele não reconhecerá. A forma de evitar isso é colocar antes das aspas internas do texto o sinal (\) como na segunda atribuição.

```flor
texto_com_aspas_correto = "Este dado é do \"tipo\" texto!"
// texto_com_aspas_correto: Este dado é do "tipo" texto!
```

> Uma outra funcionalidade legal do sinal (\) é quando usado junto com a letra `n`. Ao ver isso, o texto irá para a próxima linha

```flor
texto_de_duas_linhas = "Este dado é do\ntipo texto!"
// texto_de_duas_linhas:
// Este dado é do
// tipo texto!
```

<br />

#### Operações com texto

**_Concatenação:_**
Uma operação interessante que podemos fazer com dados do tipo texto é juntar múltiplos textos em um só, e isso nós fazemos utilizando o operador de soma (+), isso mesmo, ao somar dois texto, eles se juntam :)

```flor
doguinho = "Bolinha"
mensagem = "O " + doginho + " é muito fofo."
// mensagem: O Bolinha é muito fofo.
```

No exemplo acima, atribuímos a variável _doguinho_ o texto _"Bolinha"_ e na linha seguinte fazemos uma concatenação de textos, ou seja, juntamos o texto "O ", o texto da variável _doguinho_ e o texto " é muito fofo." usando o operador de soma (+), assim o texto final atribuído a variável mensagem é "O Bolinha é muito fofo."

Podemos também concatenar textos com outros tipos de dados, dessa forma os outros tipos são automaticamente convertidos para textos.

```flor
resultado = 10
mensagem = "O resultado da soma foi " + resultado
// mensagem: O resultado da soma foi 20
```

Aqui temos o número 10 sendo atribuído na variável _resultado_, em seguida um texto é declarado com a concatenação de "O resultado da soma foi " com o número contido em _resultado_, este número então é convertido para texto e concatenado com o texto a esquerda formando: _"O resultado da soma foi 20"_.


### Numero 
> _number_

Outro tipo básico da linguagem flor é o tipo _numero_, este aceita números inteiros e decimais permitindo a realização das mais diversas operações matemáticas.

```flor
numero_inteiro = 10
numero_inteiro_negativo = -2
numero_decimal = 0.5
numero_decimal_negativo = -0.005
```

Números tem grande usabilidade nos programas que criamos, dificilmente encontramos um programa que não faça cálculos, e para fazer isso com os números que declaramos podemos usar alguns operadores.

<br />

#### Operações com numero

**_Soma e Subtração:_**
Para somarmos dois ou mais números, basta adicionar o operador de soma(+) entre os números que deseja somar, o mesmo vale para operações de subtração, só basta usar o operador de subtração(-).

```flor
soma = 10 + 5
subtracao = 5 - 2
outra_soma = 90 + 5 + 2
outra_operacao = 60 + 5 - 5 + 12
```

Fácil não?! Basta escrever as operações que o resultado é calculado e atribuído as respectivas variáveis.
Podemos também realizar cálculos com as variáveis contanto que estas contenham um número.

```flor
soma = 10 + 5      // soma: 15
soma = soma + 5    // soma: 15 + 5 = 20
```

No exemplo acima, na segunda linha, usamos uma variável para realizar uma soma.

Uma coisa importante a se notar, é que usamos a variável dos dois lados da atribuição. O que acontece nesse caso é que a expressão à esquerda é calculada antes da atribuição ocorrer e só depois de ter o resultado calculado é atribuído a variável. Como a variável _soma_ possui um valor anterior, esse valor é operado na soma com _5_ e o resultado é jogado de novo na variável _soma_, caso a variável não tivesse valor anterior, ocorreria um [erro de compilação]().

<br/>

**_Multiplicação e Divisão:_**
A multiplicação e a divisão funciona de maneira muito semelhante a soma e subtração. O operador a ser usado para multiplicar valores é o operador (*) e para divisão, o operador (/).

```flor
multiplicacao = 5 * 2
divisao_com_multiplicacao = 10 / 2 * 5
resultado = multiplicacao / divisao_com_multiplicacao
```

Como exemplificado no exemplo a cima, é muito parecido com somar e subtrair, só muda os operadores.

> **Nota: Expressões Numéricas**
>
> A ordem das operações realizadas por essas operações respeita a regra as expressões numéricas na matemática, com multiplicações e divisões operadas primeiramente na ordem da esquerda para direita, seguida de somas e subtrações também na ordem da esquerda para direita.

```flor
divisao_com_multiplicacao = 10 / 2 * 5    // 10 / 2 * 5 => 10 / 2 = 5 * 5 = 25
```

> No caso de querermos alterar a prioridade de determinada operação, usamos parênteses de forma semelhante as expressões numéricas na matemática.

```flor
divisao_com_multiplicacao = 10 / (2 * 5)    // 10 / (2 * 5) => 10 / (2 * 5 = 10) = 10 / 10 = 1
expressao_numerica = 10 + 2 * 5             // 10 + 2 * 5 => 10 + (2 * 5 = 10) = 10 + 10 = 20
expressao_numerica = (10 + 2) * 5           // (10 + 2) * 5 => 10 + 2 = 12 * 5 = 60
```

<br/>

**_Resto:_**
Aqui temos mais um operador, o operador de resto(%) é usado também de forma semelhante aos outros e possui uma função diferente. A operação resultante da operação de resto retorna um número inteiro que corresponde ao resto da divisão dos dois operandos. Vejamos um exemplo:

```flor
resultado = 12 / 5   // resultado: 2.4
resto = 12 % 5       // resto: 2
```

Acima temos uma expressão usando o operador de resto, como dito acima, a operação resulta no resto da divisão dos dois números, no caso, 12 / 5 resulta em 2 com o resto 2, e este resto que é retornado.

> Obs.: Em uma expressão, o operador de módulo(%) possui a mesma prioridade dos operadores de multiplicação(*) e divisão(/).

<br/>

**_Exponenciação:_**
Em flor é permitido fazer operações de exponenciação através do operador de exponenciação (^). O cálculo é feito tomando como base o número a esquerda do operador e com valor a direita como expoente.

```flor
valor = 2^3       // valor: 8
valor = 4^(1/2)   // valor: 2
valor = 2^-1      // valor: 0.5
valor = 100^0     // valor: 1
```

> Obs.: Na expressão, a operação de exponencial tem maior precedência que as demais, logo ela é calculada primeiro que todas as outras.

```flor
valor = 2^3+1    // valor = 9 
valor = 2^(3+1)  // valor = 16
```

> Nota: Observe no exemplo acima que a primeira linha realiza o processo de exponenciação primeiramente tomando como expoente o número 3 pois a operação de adição como tem menor prioridade será calculada só depois, logo o cálculo é feito da seguinte forma: 2^3 = 8 + 1 = 9.

> Na segunda operação com o uso dos parênteses, a operação segue esse cálculo: (3+1) = 4 => 2^4 = 16


### Booleano 
> _boolean_

Agora o tipo _booleano_. Variáveis booleanas podem receber dois valores: `verdadeiro` e `falso`. Eles são usados em operações de lógica matemática para verificação de condições, como saber se um número é maior que outro, ou se um texto é igual a outro, entre diversas outras possibilidades. O valores booleanos são muito importantes para controlar o fluxo de um programa como determinar, por exemplo, que bloco de código será executado dependendo de uma condição verdadeira ou falsa. Controle de fluxo é abordado na seção [Controle de Fluxo]().

Vejamos como atribuir tipos booleanos:
```flor
condicao_verdadeira = verdadeiro
condicao_falsa = falso
```

Existem alguns operadores comparadores que retornam booleanos quando são usados entre valores, por exemplo:

```flor
cinco = 5
zero = 0
maior_que = cinco > zero    // Retorna verdadeiro pois 5 é um número maior que 0
menor_que = cinco < zero    // Retorna falso pois 5 não é maior que 0
maior_igual = cinco >= zero // Retorna verdadeiro pois 5 é um número maior ou igual a 0
menor_igual = cinco <= zero // Retorna falso pois 5 não é maior, nem igual que 0
```

Para testes de igualdades e diferenças, existem dois operadores para cada, um sinal (==|!=) e outro para representar a operação por extenso (igual a|diferente de) para facilitar a legibilidade:

```flor
hey = "hey"
listen = "listen"
igualdade = hey == listen            // Retorna falso pois o texto "hey" é diferente de "listen"
igualdade = hey igual a listen       // Retorna falso pois o texto "hey" é diferente de "listen"
diferenca = hey != listen            // Retorna verdadeiro pois o texto "hey" é diferente de "listen"
diferenca = hey diferente de listen  // Retorna verdadeiro pois o texto "hey" é diferente de "listen"
```
> Observe que o operador de igualdade (==) é composto por dois iguais (=) para que a linguagem consiga distinguir quando está sendo feita uma operação de atribuição, que utiliza o operador (=), ou uma comparação de igualdade, no qual se utiliza (==)

Os booleanos ganham muito poder quando utilizados entre operações de [lógica matemática](https://pt.wikipedia.org/wiki/L%C3%B3gica_matem%C3%A1tica) (análise de proposições), mas isso veremos na seção [Controle de Fluxo]() que é abordado mais a frente.