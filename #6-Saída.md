## Saída

O comando `PRINT α` imprime no terminal o número literal, ou, caso `α` seja uma área de armazenamento como `REG0`, imprime o conteúdo de $R_0$. Uma quebra de linha é feita após a impressão caso seja utilizado `PRINTLN` em vez de `PRINT`.

#### Exemplo

```
print 255 ; Imprime 255

add 3 5 reg0
print reg0 ; Imprime 8
```

A keyword `PRINT` também pode ser usada para imprimir texto usando o comando `PRINT "{s}"`, onde `{s}` é uma string. Note que, o comando `PRINT "REG0"` (com aspas) produz um resultado diferente do comando `PRINT REG0`.

#### Exemplo

```
println "Aqui vai um exemplo de impressão."
println "Contando: 1, 2, 3, 4, 5..."
```

Um detalhe importante de usar a keyword `PRINT` para imprimir strings é que ela não produz uma quebra de linha ao final do texto, portanto, você pode usar o caractere de escape `\n` para produzir uma quebra de linha, ou, usar a keyword `PRINTLN`.

Os seguintes caracteres de escape podem ser utilizados ao imprimir strings:
- \n: Quebra de linha
- \b: Backspace
- \t: Tabulação horizontal
- \v: Tabulação vertical
- \r: Retorno de carro
- \\\\: Contrabarra
- \\": Aspas
- \\/: Barra

### Impressão via envio a OUTPUT

Também é possível imprimir valores enviando-os a `OUTPUT`. Toda instrução com quarto operando `OUTPUT` irá imprimir o valor do resultado da ULA. Por isso, você pode encurtar algumas coisas como:

```
ADD REG0 1 REG0 ; REG0 = REG0^2
PRINT REG0
```

para:

```
ADD REG0 1 OUTPUT
```

> Note que, a forma encurtada não armazena o valor de $R_0 + 1$ em $R_0$, portanto, avalie com cuidado quando o envio direto para a OUTPUT pode ser usado.

> A keyword `OUTPUTLN` também pode ser usada tal qual `PRINTLN`, imprimindo uma quebra de linha ao final. 

### Diretiva `char`

Ao habilitar a diretiva `char` usando o comando `#pragma char true`, qualquer número impresso no terminal será convertido para seu respectivo caractere, por exemplo: ao executar o comando `PRINT 65` com a diretiva habilitada, será impresso o caractere `A` no terminal.