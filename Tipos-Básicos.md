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

_Concatenação:_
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

_Soma e Subtração:_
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

No exemplo acima, na segunda linha usamos uma variável para realizar um soma, uma coisa importante a se notar, é que usamos a variável dos dois lados da atribuição, o que acontece nesse caso é que o expressão a esquerda é calculada antes da atribuição ocorrer e só depois de ter o resultado calculado é atribuído a variável. Como a variável _soma_ possui um valor anterior, esse valor é operado na soma com _5_ e o resultado é jogado de novo na variável _soma_, caso a variável não tivesse valor anterior, ocorreria um [erro de compilação]().