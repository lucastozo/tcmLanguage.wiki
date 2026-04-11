## Pragmas

Pragmas, ou diretivas, são construções que definem como o pré-processador da linguagem processará código. Elas modificam o comportamento do interpretador diante de algumas instruções.

### Define

A diretiva `#define` cria um macro (apelido) para um número ou palavra qualquer, você pode usar tanto o apelido quanto o nome original para referenciar a mesma coisa. Ela segue a sintaxe `#define macro α`, onde `macro` é o apelido que se dará para `α`, que pode ser qualquer coisa, como um número, o nome de um registrador, etc.

O nome do macro deve seguir algumas restrições: não pode ser um número e nem uma palavra reservada. Os seguintes macros são exemplos **INVÁLIDOS**:

- `1`
- `200`
- `add`
- `input`

#### Exemplo

```
#define PLAYER_HEALTH REG0
#define ONE_HUNDRED 100
copy ONE_HUNDRED PLAYER_HEALTH
println REG0
```

O programa acima imprime o valor `100`, pois, o valor 100 foi atribuído ao registrador $R_0$ graças ao apelido `PLAYER_HEALTH`, que referencia $R_0$.

### Lista de pragmas (diretivas)

Pragmas seguem a sintaxe `#pragma {diretiva} {true/false}`, onde você habilita/desabilita a diretiva escolhida usando `true` ou `false`.

Quanto a `{diretiva}`, elas podem ser qualquer uma das seguintes diretivas:

- `overflow`, quando habilitado, permite o interpretador executar instruções aritméticas que causem overflow (e underflow), em vez de resultar em erro.
- `char`, quando habilitado, faz com que números enviados para a saída sejam convertidos para caracteres.
- `signed`, quando habilitado, trata números enviados para a saída como números com sinal.
- `string_input`, quando habilitado, muda o modo de entrada do usuário para string. Dessa forma, a entrada do usuário é armazenada na input ram. Para mais informações, leia a seção de **Entrada**.

Essas diretivas podem ser habilitadas e desabilitadas a vontade em qualquer momento do código, cada instrução vai obedecer a configuração atual das diretivas.

#### Exemplo

```
PRINTLN 65 ; Imprime o número 65
#pragma char true
PRINTLN 65 ; Imprime o caractere 'A'
#pragma char false

#pragma overflow true
ADD 255 1 REG0 ; REG0 recebe valor 0
SUB 0 1 REG0 ; REG0 recebe valor 255
#pragma overflow false

#pragma signed true
PRINTLN 127 ; Imprime 127 normalmente
PRINTLN 128 ; Imprime -128
#pragma signed false
```
