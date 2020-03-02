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
