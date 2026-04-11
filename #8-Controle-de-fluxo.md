## Controle de fluxo

Uma instrução para definir qual será a próxima instrução é essencial, para isso serve a keyword `GOTO`. Ela pode ser usada de algumas maneiras:

- `GOTO α`, onde `α` é a n-ésima instrução*.
- `GOTO l`, onde `l` é o identificador de um `label`.
- `GOTO s`, onde `s` é o identificador de uma `subroutine`.

> *Embora você possa usar o `GOTO` para ir até a n-ésima instrução, isso não é recomendado, pois, caso você adicione uma instrução antes dela, você irá executar a instrução errada. Uma boa prática é usar `label`.

### Label

Um **label** nada mais é do que uma marcação/rótulo na "fita de instruções", nomeando uma posição específica nela. Isso é interessante pois você não precisa mais saber o número da instrução que você quer pular para, mas sim um nome de sua escolha.

Você pode declarar um label usando o comando `LABEL {nome_da_label}`. Com uma label definida, você pode usar a instrução `GOTO {nome_da_label}` para ir até aquela posição.

#### Exemplo

```
print 1
goto skip
print 2 ; Isso não será executado!

label skip
print 3
```

O programa acima imprime os números `1` e `3` devido ao uso de `GOTO` para pular a instrução `PRINT 2`. Note que o uso da label facilita a identificação de para onde o fluxo vai.

#### Loops

Você pode usar o comando `GOTO` para criar um loop no seu programa. Por exemplo:

```
label loop
print 0
goto loop
```

O programa acima imprime o número 0 infinitamente, uma vez que a instrução `GOTO loop` é executada incondicionalmente.

Você pode executar o `GOTO` apenas caso uma condição seja atentida como no exemplo a seguir:

```
label loop
    print reg0 ; Instrução executada 10 vezes
    inc reg0
    if reg0 < 10 then
        goto loop
    end if
```

O exemplo acima executa as instruções dentro do loop 10 vezes, imprimindo na tela os valores 0, 1, 2, ..., 9.

### Subroutine

Uma **subrotina** se comporta como um procedimento de linguagens de programação comuns. Ela é um trecho de código que, geralmente, será executado mais de 1 vez, e, portanto, usa-se uma subrotina para diminuir a repetição de código, sendo possível chamar ela múltiplas vezes para realizar a mesma ação. Após a execução de uma subrotina, o programa volta para onde estava antes da chamada.

Você pode declarar uma subrotina usando o comando `SUBROUTINE {nome_da_subrotina}`. Além disso, você sempre deve adicionar a keyword `RETURN` ao final para voltar onde estava antes de chamar a subrotina. Uma subrotina pode ser chamada da mesma forma que um label.

#### Exemplo

```
copy 10 reg0
goto reg0_calculo ; Chamando a subrotina, voltaremos para cá quando ela acabar
print reg0
halt

; A subrotina executa a fórmula REG0 = (REG0^2)/2
subroutine reg0_calculo
mul reg0 reg0 reg0
div reg0 2 reg0
return ; Fim de subrotina, voltaremos para onde estávamos
```

#### Comportamento inesperado

Uma subrotina pode ser executada de forma indevida, isto é, sem o uso de uma chamada. Tenha em mente que as instruções dentro de uma subrotina são instruções como qualquer outra, e, portanto, o interpretador as executará quando o contador de programa apontar para elas.

```
goto print_1 ; Chamada normal
print 2 ; Instrução que será executada após o fim da subrotina
; A partir daqui, a subrotina será executada novamente indevidamente
subroutine print_1
print 1
return
```

No exemplo acima, a subrotina é chamada uma vez normalmente, após a finalização da subrotina, o programa volta para onde estava e executa a instrução `PRINT 2`. Após isso, a próxima instrução a ser executada é `PRINT 1`, instrução essa que pertence a uma subrotina, ou seja, o interpretador começou a executar código pertencente a uma subrotina sem que tenha tido uma chamada. Ao tentar executar a instrução `RETURN`, o programa resultará em erro `Call stack empty`, pois a pilha de chamada estava vazia, devido a subrotina não ter sido chamada, fazendo com que o endereço de retorno não fosse adicionado na pilha.

Isto também pode acontecer caso você adicione subrotinas no início do programa, por exemplo:

```
subroutine print_1
print 1
return

; Gostaria que o programa iniciasse aqui!
goto print_1
```

No exemplo acima, o programa inicia executando a instrução `PRINT 1`, e, logo em seguida, executa a instrução `RETURN`, que, novamente, causa erro `Call stack empty`.

Você pode **contornar isso** de algumas maneiras. Caso você prefira manter as **subrotinas no topo** do programa, você pode usar uma instrução `GOTO` para pular para um label onde o programa principal inicia. Alternativamente, caso você prefira manter as **subrotinas no fim** do programa, você pode adicionar uma instrução `HALT` ao fim do programa principal.