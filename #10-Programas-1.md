## Programas 1

Vamos escrever alguns programas relativamente simples para praticar.

### N-ésimo termo de Fibonacci

Vamos começar escrevendo um programa que imprima os $N$ primeiros termos da sequência de Fibonacci. Usaremos o registrador $R_0$ para definir o n-ésimo termo que iremos computar, vamos definir com o valor $10$, então vamos imprimir os primeiros 10 termos da sequência. Nós podemos fazer isso com a seguinte instrução:

```
COPY 10 REG0
```

A cada iteração, vamos diminuir o valor contido em $R_0$, quando chegar em 0, sabemos que executamos $N$ iterações.

Precisamos também definir os valores iniciais, vamos usar $R_1$ e $R_2$ como termos da sequência e $R_3$ para armazenar $R_1 + R_2$.

```
COPY 0 REG1
COPY 1 REG2
```

Vamos escrever o loop que soma até obter o n-ésimo resultado, o código do loop é o seguinte:

```
label lab_loop
ADD REG1 REG2 REG3
COPY REG2 REG1
COPY REG3 REG2
DEC REG0
IF REG0 > 0 THEN : GOTO lab_loop : END IF
```

Finalmente, precisamos imprimir o termo calculado, fazemos isso com a seguinte instrução:

```
PRINTLN REG1
```

O **programa final**, portanto, é o seguinte:

```
COPY 10 REG0

COPY 0 REG1
COPY 1 REG2

label lab_loop
ADD REG1 REG2 REG3
COPY REG2 REG1
COPY REG3 REG2
DEC REG0
IF REG0 > 0 THEN : GOTO lab_loop : END IF

PRINTLN REG1
```

Se executarmos esse código, devemos ver impresso na tela o número 55.

### Fatorial de N

Vamos começar armazendo $N$ em $R_0$ para calcular $N!$, vamos começar com o número 5.

```
COPY 5 REG0
```

Precisaremos reservar um registrador para identificar quantas iterações já fizemos, e outro registrador para acumular o resultado das multiplicações.

```
COPY 1 REG1 ; iteracoes
COPY 1 REG2 ; acumulador
```

Agora podemos fazer o código do loop principal que realiza as multiplicações $1 \cdot 2 \cdot 3 \cdot ... \cdot n$.

```
label lab_loop
MUL REG1 REG2 REG2
INC REG1
IF REG1 < REG0 THEN : GOTO lab_loop : END IF
```

Agora, precisamos imprimir o resultado

```
PRINTLN REG2
```

O **programa final** é o seguinte:

```
COPY 5 REG0

COPY 1 REG1 ; iteracoes
COPY 1 REG2 ; acumulador

label lab_loop
MUL REG1 REG2 REG2
INC REG1
IF REG1 <= REG0 THEN : GOTO lab_loop : END IF

PRINTLN REG2
```

Se executarmos esse código, devemos ver impresso na tela o número 120.

### Raiz quadrada inteira de N

Para calcularmos a raiz quadrada inteira de um número, vamos usar a estratégia de elevar um contador ao quadrado até que o resultado seja maior que N, o resultado correto será o número anterior. Podemos visualizar como $\lfloor \sqrt{N} \rfloor = i - 1,\ i^2 > N$.

Vamos novamente usar $R_0$ para armazenar o valor de $N$, vamos começar com $N=64$.

```
COPY 64 REG0
```

E então, reservaremos $R_1$ para atuar como o contador, e $R_2$ para salvar os valores de $R_1 \cdot R_1$. Incrementando $R_1$ até que $R_2 \gt N$.

```
label lab_loop
INC REG1
MUL REG1 REG1 REG2
IF REG2 <= REG0 THEN : GOTO lab_loop : END IF
```

No entando, quando o loop terminar de ser executado, $R_1$ terá a raiz quadrada inteira de $N+1$, então, devemos subtrair 1 do valor de $R_1$.

```
DEC REG1
```

E então, podemos imprimir o resultado

```
PRINTLN REG1
```

O **programa final** é o seguinte:

```
COPY 64 REG0

label lab_loop
INC REG1
MUL REG1 REG1 REG2
IF REG2 <= REG0 THEN : GOTO lab_loop : END IF

DEC REG1

PRINTLN REG1
```

Se executarmos esse código, devemos ver impresso na tela o número 8.

---

Escrevendo os programas desta seção, temos uma ideia melhor de como efetivamente programar usando a linguagem, eles são relativamente simples, e por isso, um bom ponto de partida. Já nos habituamos com condicionais, loops e movimentação de dados em geral.

Na seção Programas 2, vamos escrever mais programas, com a diferença de que eles serão um pouco mais complexos.