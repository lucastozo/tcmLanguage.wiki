## Programas 3

Nesta última seção, vamos escrever códigos complexos, eles **não vão usar outras partes do computador que já não tenhamos visto**, porém os códigos são naturalmente mais difíceis.

### Conjectura de Collatz

A conjectura propõe: comece com qualquer número inteiro positivo, se for par, divida por 2. Se for ímpar, multiplique por 3 e some 1. A conjectura afirma que, repetindo o processo, a sequência sempre chegará a 1. Vamos escrever um programa para simular isso.

Vamos ler a entrada do usuário e **aplicar as regras** a partir deste valor.

```
COPY INPUT REG0
```

E então vamos usar um loop que **aplicará estas operações** enquanto o resultado ser maior que 1.

```
label lab_loop
MOD REG0 2 REG1 ; Se 0, então REG0 é par, se não, é ímpar
IF REG1 = 0 THEN : DIV REG0 2 REG0 : END IF
IF REG1 != 0 THEN : GOTO sub_impar : END IF

PRINTLN REG0
IF REG0 > 1 THEN : GOTO lab_loop
```

E, por fim, implementamos a simples subrotina que aplica o **caso do número ser ímpar**.

```
subroutine sub_impar
MUL REG0 3 REG0
ADD REG0 1 REG0
RETURN
```

O **programa final** é o seguinte:

```
COPY INPUT REG0

label lab_loop
MOD REG0 2 REG1 ; Se 0, então REG0 é par, se não, é ímpar
IF REG1 = 0 THEN : DIV REG0 2 REG0 : END IF
IF REG1 != 0 THEN : GOTO sub_odd : END IF

PRINTLN REG0
IF REG0 > 1 THEN : GOTO lab_loop : END IF

HALT

subroutine sub_odd
MUL REG0 3 REG0
ADD REG0 1 REG0
RETURN
```

Se executarmos esse programa inserindo a entrada 3, devemos ver impresso o seguinte:

```
10
5
16
8
4
2
1
```

### Verificar se um número é primo

Vamos fazer um algoritmo que verifica **se um número é primo** testando se ele é divisível **apenas por números ímpares de 3** até sua raiz quadrada. Se encontrar um divisor, o número não é primo. Caso contrário, é primo.

Vamos começar tratando as entradas mais simples: números abaixo de 2 não são primos, e **2 é o único primo par**. Vamos tirar isso do caminho:

```
COPY INPUT REG0

IF REG0 = 2 THEN : GOTO yes_prime : END IF
IF REG0 <= 1 THEN : GOTO not_prime : END IF
```

A partir disso, vamos **verificar se $N$ é divisível por algum número ímpar**, precisamos verificar isso a partir de 3, até $\sqrt{N}$.

```
COPY 3 REG1
NRT REG0 2 REG2 ; Raiz 2 de REG0

label loop
MOD REG0 REG1 REG3
IF REG3 = 0 THEN : GOTO not_prime : END IF

ADD REG1 2 REG1 ; Podemos pular para o próximo ímpar direto
IF REG1 <= REG2 THEN : GOTO loop : END IF
```

O **programa final** é o seguinte:

```
COPY INPUT REG0
IF REG0 = 2 THEN : GOTO yes_prime : END IF
IF REG0 <= 1 THEN : GOTO not_prime : END IF

COPY 3 REG1
NRT REG0 2 REG2 ; Raiz 2 de REG0

label loop
MOD REG0 REG1 REG3
IF REG3 = 0 THEN : GOTO not_prime : END IF

ADD REG1 2 REG1
IF REG1 <= REG2 THEN : GOTO loop : END IF

label yes_prime
println "is prime"
halt

label not_prime
println "not prime"
```

Teste o programa inserindo algumas entradas para verificar se ele responde conforme o esperado.

### Bubble sort

Vamos ler números do usuário, **armazenando-os na memória**, até que ele digite o número 0, sinalizando que ele terminou. Estes números vão ser o que vamos **ordenar**.

```
label ask_number
    PRINT "Digite um número (0 para parar): "
    COPY INPUT RAM ; Envia o número para a memória
    IF RAM = 0 THEN : GOTO exit : END IF
    INC CURSOR
    GOTO ask_number
```

Quando o usuário terminar de digitar, fazemos a verificação do **caso trivial**, caso ele não tenha digitado nenhum número ou apenas um, o processo de ordenação **não precisa ser feito**.

```
label exit
    IF CURSOR <= 1 THEN : GOTO lab_end : END IF
    SUB CURSOR 1 REG29 ; Guarda qtd números da lista - 1 (para o loop)
```

E então podemos fazer os dois loops do bubble sort. Caso o elemento $A_i$ seja maior do que o elemento $A_{i+1}$, devemos **trocá-los** de posição de tal forma que $A_i < A_{i+1}$ para todos os elementos da lista. Percorremos toda a lista fazendo as trocas necessárias e, repetimos isso até que **nenhuma troca tenha sida realizada**.

```
label loop_a
    COPY 0 CURSOR
    COPY 0 REG20

    label loop_b
        COPY RAM REG0 ; Elemento A_i -> REG0
        INC CURSOR
        COPY RAM REG1 ; Elemento A_i+1 -> REG1
        IF REG0 > REG1 THEN
            GOTO swap ; Se A_i > A_i+1, troca necessária
        END IF
        IF CURSOR < REG29 THEN
            GOTO loop_b ; Repita o loop interno até chegar ao fim
        END IF
        IF REG20 = 1 THEN
            GOTO loop_a ; Se uma troca foi feita, repita o loop externo
        END IF

    GOTO lab_end ; Irá para lab_end quando os dois loops terminarem
```

> Identação foi utilizada para facilitar a compreensão destes loops aninhados. Porém, eles não são necessários para o funcionamento do programa.

A subrotina para **realizar a troca** dos elementos na memória é simples, ele pode ser implementado desta maneira:

```
subroutine swap
    COPY REG0 REG10 ; REG10 serve como temporário para a troca
    DEC CURSOR
    COPY REG1 RAM
    INC CURSOR
    COPY REG10 RAM

    COPY 1 REG20 ; Definir flag sinalizando que houve troca
    RETURN
```

E, finalmente, para **imprimirmos todos os números** da memória (que, neste ponto, já estão ordenados), basta movermos o ponteiro para a posição 0, e, a partir daí, imprimir cada valor da memória.

```
label lab_end
    COPY 0 CURSOR
    label lab_output
    PRINTLN RAM
    INC CURSOR
    IF CURSOR <= REG29 THEN : GOTO lab_output : END IF
```

O **programa final** é o seguinte:

```
label ask_number
    PRINT "Digite um número (0 para parar): "
    COPY INPUT RAM ; Envia o número para a memória
    IF RAM = 0 THEN : GOTO exit : END IF
    INC CURSOR
    GOTO ask_number

label exit
    IF CURSOR <= 1 THEN : GOTO lab_end : END IF
    SUB CURSOR 1 REG29 ; Guarda qtd números da lista - 1 (para o loop)

label loop_a
    COPY 0 CURSOR
    COPY 0 REG20

    label loop_b
        COPY RAM REG0
        INC CURSOR
        COPY RAM REG1
        IF REG0 > REG1 THEN
            GOTO swap
        END IF
        IF CURSOR < REG29 THEN
            GOTO loop_b
        END IF
        IF REG20 = 1 THEN
            GOTO loop_a
        END IF

    GOTO lab_end

subroutine swap
    COPY REG0 REG10
    DEC CURSOR
    COPY REG1 RAM
    INC CURSOR
    COPY REG10 RAM

COPY 1 REG20
RETURN

label lab_end
    COPY 0 CURSOR
    label lab_output
    PRINTLN RAM
    INC CURSOR
    IF CURSOR <= REG29 THEN : GOTO lab_output : END IF
```

Se executarmos esse programa inserindo a entrada $\{30,40,10,50,20,0\}$ devemos ver impresso o seguinte:

```
10
20
30
40
50
```

---

Este é o maior nível de **complexidade** que será abordado nessa wiki. Evidentemente, programas mais complexos podem ser escritos para serem executados por esse interpretador. No entanto, essa wiki tem como objetivo apenas **servir como um "norte"** para começar a escrever seus próprios programas.