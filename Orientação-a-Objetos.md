A programação orientada a objetos (POO) é um conhecimento indispensável no mundo da programação, a grande maioria dos programas que são implementados hoje utilizam a orientação a objetos como paradigma principal e está na grade de muitos cursos de programação ao redor do mundo. A POO define um modelo onde funcionalidades e estados encapsulados em objetos e estes podem se comunicar um com o outro.

Para o suporte a POO, Flor permite a definição de classes e interfaces, podendo definir suas propriedades e métodos, com modificadores de acesso público, privado e estático, e utilizar de herança para sua composição.

### Classes

A criação de uma `classe` permite definir um modelo de dados do qual vários objetos podem ser criados. Para criar um `classe` em Flor utilizamos as palavras-chave `definir classe` seguido do seu nome e de todos os seus metadados finalizando com a palavra-chave `fim`.

```flor
definir classe Estudante
  propriedades: nome turma
  construtor: funcao (nome, turma)
    #nome = nome
    #turma = turma
  fim
fim

estudante1 = novo Estudante("Gabriel", "1-A")
estudante2 = nova Estudante("Amanda", "2-B")

escrever(estudante1)  // Ex.: Estudante :: { nome => "Gabriel", turma: "1-A" }
escrever(estudante2)  // Ex.: Estudante :: { nome => "Amanda", turma: "2-B" }
```

Uma vez definida uma `classe` vários `objetos` podem ser criados a partir dessas classes utilizando as palavras-chave `novo` e `nova`, seguido dos argumentos definidos no `construtor` da `classe` definida. Vejamos alguns recursos utilizados na definição da `classe` `Estudante` e como esta pode adquirir mais funcionalidades.

#### Propriedades

As `propriedades` de uma `classe` definem as características de um `objeto`, podendo variar ao longo do programa. Essas permitem armazenar valores que podem definir o estado do `objeto`. Para anotar uma `propriedade` a uma `classe` usa-se a palavra-chave `propriedades` seguida pelo operador `:`, após isso, as propriedades podem ser escritas separadas por um espaço. Vejamos alguns exemplos:

```flor
definir classe Estudante
  propriedades: nome turma
fim
definir classe Animal
  propriedades:
    especie
    habitat
    comida_preferida
fim
```

Uma vez definida uma propriedade ela possui valor `nulo`, caso o programador queira definir uma valor padrão, basta utilizar da `atribuição` a `propriedade`.

```flor
definir classe Estudante
  propriedades:
    turma = "1-A"
fim
estudante = novo Estudante()
escrever(estudante) // Ex.: Estudante :: { turma => "1-A" }
```

> A declaração de uma `propriedade` não é obrigatória e pode ser omitida, porém não é recomendado omitir alguma `propriedade` que esteja sendo utilizada pois pode confundir o programador por achar que a `propriedade` oculta não exista.

#### Construtor
#### Métodos
#### Modificadores de Acesso
#### Herança

### Interfaces