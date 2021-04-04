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

### Lista 
> _list_

As _listas_ representam um conjunto de dados dinâmicos, ou seja, não possui tamanho fixo nem um tipo específico e aão utilizados para agrupar vários dados em uma única sequência de valores. Com as _listas_ também é possível modificar o fluxo de um programa, uma vez que através do métodos de laços, um mesmo bloco de código pode ser executado para cada elemento de uma __lista__. Controle de fluxo é abordado na seção [Controle de Fluxo]().

Vejamos como criar listas:
```flor
lista_vazia = []
lista_com_elemento_unico = [10]
lista_com_varios_elementos = ["Ana", "Maurício", "Alice"]
```

> Observe que para criar uma _lista_ utiliza-se colchetes _[]_ para delimitar o começo e o fim da _lista_. Os elementos na lista são separados por vírgulas (_,_).

Para realizar operações em uma _lista_, como adicionar ou remover elementos de _listas_ já criadas, Flor fornece alguns métodos para auxiliar o programador, vejamos alguns desses abaixo.

**_Adicionar elementos:_**
Para adicionar elementos em uma _lista_, é possível utilizar três métodos principais, o `adicionar`, `adicionar_no_inicio` e o `inserir`.

```flor
alunos = []
alunos.adicionar("Ana")                // ["Ana"]
alunos.adicionar_no_inicio("Alice")    // ["Alice", "Ana"]
alunos.inserir("Mauricio", 1)          // ["Alice", "Mauricio", "Ana"]
```

Todos os métodos acima adicionam um elemento a _lista_, suas diferenças são simples: `adicionar` insere um elemento no final da _lista_, `adicionar_no_inicio` insere no começo da lista e por fim, `inserir` adiciona um elemento em uma determina posição da lista.

> Note que `inserir` com a posição especificada '1' adicionou o elemento "Mauricio" na segunda posição da lista. Isso ocorre porque em flor as listas são indexadas a partir da posição 0, logo, o primeiro elemento está na posição 0, o segundo na posição 1 e assim por diante.

**_Acessando os elementos:_**
Para acessar um determinado elemento de um lista é muito simples, basta especificar a posição do elemento entre colchetes (_[]_) logo após a variável que contém a lista.

```flor
alunos = ["Alice", "Mauricio", "Ana"]
alice = alunos[0]
mauricio = alunos[1]
ana = alunos[2]
```

**_Removendo elementos:_**
Para remover um elemento de uma lista flor fornece quatro métodos, `remover_ultimo_elemento`, `remover_primeiro_elemento`, `remover_elementos` e `remover_elemento`.

```flor
estados = ["Acre", "Alagoas", "Amapá", "Amazonas", "Bahia", "Ceará"]
estados.remover_ultimo_elemento()    // ["Acre", "Alagoas", "Amapá", "Amazonas", "Bahia"]
estados.remover_primeiro_elemento()  // ["Alagoas", "Amapá", "Amazonas", "Bahia"]
estados.remover_elementos(0, 2)      // ["Amazonas", "Bahia"]
estados.remover_elemento(1)          // ["Amazonas"]
```

Os dois primeiros métodos `remover_ultimo_elemento` e `remover_primeiro_elemento` respectivamente, removem o ultimo elemento e o primeiro elemento da lista. O método `remover_elementos` remove uma determinada quantidade de elementos a partir de uma determinada posição, o primeiro argumento do método é a posição inicial para deleção e o segundo argumento é a quantidade que deve ser removida, logo no exemplo acima, são removidos 2 elementos da lista a partir da posição 0. O ultimo método `remover_elemento` remove um único elemento em uma determinada posição.

**_Outros métodos:_**
A linguagem Flor fornece vários outros métodos para operar uma lista, auxiliando o programador em diversas tarefas. Abaixo pode ser conferido alguns exemplos. Para consultar todos os métodos disponíveis verifique a seção [Biblioteca Padrão]()

```flor
estados = ["Acre", "Alagoas", "Amapá", "Amazonas", "Bahia", "Ceará"]
estados.tamanho               // 6
estados.inverter()            // ["Ceará", "Bahia", "Amazonas", "Amapá", "Alagoas", "Acre"]
estados.obter_sublista(0, 2)  // ["Ceará", "Bahia"]
estados.indice("Bahia")       // 1
```

### Dicionários 
> _dict_, _Map_

O _dicionario_ assim como a _lista_ é um tipo agrupador de dados, sua principal diferença da lista é que ao invés de adicionar os elementos em uma sequência, o tipo _dicionario_ trabalha com chaves e valores, adicionando o dado inserido associado a uma chave do tipo _texto_ para a sua recuperação. Vejamos um exemplo.

```flor
dicionario_vazio = {}
boletim_escolar = { "Ana": 10, "Mauricio": 9, "Alice": 9.5 }
capitais = { "PA": "Belém", "CE": "Fortaleza", "MG": "Belo Horizonte" }
```

Um dicionário é construído utilizando as chaves (_{}_) e cada par de chave/valor são separados por vígulas (,). A chave deve ser sempre do tipo _texto_ e com o sinal dois pontos (_:_) é atribuído seu valor.

**_Acessando e adicionando dados:_**
Para acessar um determinado valor em um _dicionario_, basta especificar sua chave entre colchetes após a variável que contém o dicionário. Da mesma forma, é possível adicionar novos dados ao _dicionario_, basta especificar a chave e atribuir o valor como uma variável qualquer.

```flor
boletim_escolar = { "Ana": 10, "Mauricio": 9, "Alice": 9.5 }
nota_da_alice = boletim_escolar["Alice"]         // 9.5
nota_do_mauricio = boletim_escolar["Mauricio"]   // 9
boletim_escolar["João"] = 7                      // { "Ana": 10, "Mauricio": 9, "Alice": 9.5, "João": 7 }
boletim_escolar["João"] = 8                      // { "Ana": 10, "Mauricio": 9, "Alice": 9.5, "João": 8 }
nota_da_sandra = boletim_escolar["Sandra"]       // Erro: Atributo não definido
```

Observe acima que utilizando a chave é possível recuperar o valor no _dicionario_, assim como adicionar novos dados passando um novo valor associado a uma nova chave, caso a chave já exista, o valor é substituído. Caso o programador tente acessar um dado com uma chave não existente no dicionário o programa lançará um erro. É possível verificar se uma chave existe no dicionário através do método `possui`:

```flor
boletim_escolar = { "Ana": 10, "Mauricio": 9, "Alice": 9.5, "João": 8 }
boletim_escolar.possui("Sandra")  // falso
boletim_escolar.possui("Ana")     // verdadeiro
```