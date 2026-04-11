## Programas 2

Nesta seção, vamos escrever alguns códigos mais complexos que exploram mais as capacidades do computador, aqui, veremos códigos que usam **entrada**, **memória RAM**, e **subrotinas**.

### Maior número inserido

Começaremos com um programa que lê números do usuário, e, no final, imprime o **maior número inserido**. O usuário poderá digitar números até que ele insira o número 0, sinalizando a **parada**.

Vamos reservar $R_1$ para armazenar o maior valor, e $R_0$ para armazenar o valor digitado pelo usuário.

Para armazenar um valor digitado pelo usuário em $R_0$, podemos usar o código

```
COPY INPUT REG0
```

E para decidir se devemos atualizar $R_1$, devemos verificar se $R_0 \gt R_1$.

```
IF REG0 > REG1 THEN : COPY REG0 REG1 : END IF
```

Com a lógica do programa decidida, vamos escrever o loop que permite que o usuário **digite vários números**, até que ele digite o número 0, ao mesmo tempo que atualizamos o maior número registrado.

```
label lab_loop
COPY INPUT REG0

IF REG0 > REG1 THEN : COPY REG0 REG1 : END IF

IF REG0 != 0 THEN : GOTO lab_loop : END IF
```

E para imprimirmos o maior valor registrado, basta imprimirmos o conteúdo de $R_1$.

```
PRINTLN REG1
```

O **programa final** é o seguinte:

```
label lab_loop
COPY INPUT REG0

IF REG0 > REG1 THEN : COPY REG0 REG1 : END IF

IF REG0 != 0 THEN : GOTO lab_loop : END IF

PRINTLN REG1
```

Se executarmos esse programa inserindo a entrada $\{11,33,22,0\}$ devemos ver impresso na tela o número 33.

### Média de números inseridos

Similarmente ao programa anterior, vamos receber vários números do usuário, até que ele digite 0, e, então imprimir a **média** (arredondado para baixo) dos números inseridos.

Reservaremos $R_0$ para armazenar o valor inserido, $R_1$ para acumular os valores, e $R_2$ para armazenar quantos valores foram inseridos.

Podemos obter as entradas do usuário, enquanto atualizamos devidamente $R_1$ e $R_2$ com o seguinte loop:

```
label lab_loop
INC REG2
COPY INPUT REG0
ADD REG0 REG1 REG1
IF REG0 != 0 THEN : GOTO lab_loop : END IF
```

Quando sairmos do loop, $R_2$ vai estar armazenando **1 a mais do que devia**, pois a verificação do loop é feita após incrmentar o registrador, portanto, devemos decrementar $R_0$ em 1, e então, imprimir $\frac{R_1}{R_2}$.

```
DEC REG2
DIV REG1 REG2 OUTPUTLN
```

O **programa final** é o seguinte:

```
label lab_loop
INC REG2
COPY INPUT REG0
ADD REG0 REG1 REG1
IF REG0 != 0 THEN : GOTO lab_loop : END IF

DEC REG2
DIV REG1 REG2 OUTPUTLN
```

Se executarmos esse programa inserindo a entrada $\{1,5,10,0\}$ devemos ver impresso na tela o número 5.

### Reverter uma sequência

Vamos fazer um programa que leia $N$ números fornecidos pelo usuário e imprima-os na **ordem inversa** do que foi fornecido.

O trecho a seguir requer entrada do usuário para digitar $N$ números, e, depois, lê os $N$ números, armazenando-os na memória RAM.

```
COPY INPUT REG0 ; N números a serem fornecidos
label lab_termos
COPY INPUT RAM ; Obtem entrada e armazena na memória RAM
INC CURSOR ; Avança o endereço da memória RAM
IF CURSOR < REG0 THEN : GOTO lab_termos : END IF
```

Quando os $N$ números forem fornecidos, o endereço da memória RAM estará em $N+1$, portanto, temos que começar a imprimir os termos a partir do endereço $N-1$, depois, imprimimos o termo em $N-2$, e assim sucessivamente.

```
label lab_output
DEC CURSOR // Retrocede o endereço da RAM
PRINTLN RAM ; Imprime RAM[CURSOR]
IF CURSOR > 0 THEN : GOTO lab_output : END IF
```

O **programa final** é o seguinte:

```
COPY INPUT REG0
label lab_termos
COPY INPUT RAM
INC CURSOR
IF CURSOR < REG0 THEN : GOTO lab_termos : END IF

label lab_output
DEC CURSOR
PRINTLN RAM
IF CURSOR > 0 THEN : GOTO lab_output : END IF
```

Se executarmos esse programa inserindo a entrada $\{3,11,22,33\}$ devemos ver a saída $\{33,22,11\}$.

### Montanha de caracteres

Vamos começar obtendo o tamanho da "montanha" desejada pelo usuário e armazenando em $R_2$.

```
COPY INPUT REG2 ; Tamanho da "montanha"
```

E então, vamos imprimir a parte **ascendente** da montanha. Cada linha $i$ terá $i$ caracteres '>', adicionando "\n" (*newline*) a cada linha adicionada.

```
label lab_up
INC REG1
GOTO sub_printLn
IF REG1 < REG2 THEN : GOTO lab_up : END IF ; R1++ até chegar no tamanho desejado
```

Similarmente, imprimimos a parte **descendente** da montanha. Cada linha $i$ terá $R_2 - i$ caracteres '>', considerando que a linha $i$ da parte descendente começa em 1 novamente.

```
label lab_down
DEC REG1
GOTO sub_printLn
IF REG1 > 1 THEN : GOTO lab_down : END IF
```

A lógica está definida, porém precisamos **implementar a subrotina** `sub_printLn`, responsável por imprimir a quantidade certa de caracteres em uma linha.

A subrotina simplesmente imprimirá $R_1$ caracteres '>', adicionando uma nova linha no final. Ela pode ser implementada com o seguinte código:

```
subroutine sub_printLn
COPY REG1 REG0
label sub_lab_loop
PRINT ">"
DEC REG0
IF REG0 > 0 THEN : GOTO sub_lab_loop : END IF
PRINT "\n"
RETURN
```

O **programa final** é o seguinte:

```
COPY INPUT REG2

label lab_up
INC REG1
GOTO sub_printLn
IF REG1 < REG2 THEN : GOTO lab_up : END IF

label lab_down
DEC REG1
GOTO sub_printLn
IF REG1 > 1 THEN : GOTO lab_down : END IF

HALT ; Necessário para evitar execução novamente da subrotina abaixo

subroutine sub_printLn
COPY REG1 REG0
label sub_lab_loop
PRINT ">"
DEC REG0
IF REG0 > 0 THEN : GOTO sub_lab_loop : END IF
PRINT "\n"
RETURN
```

Se executarmos esse programa inserindo a entrada 3, devemos ver impresso o seguinte:

```
>
>>
>>>
>>
>
```

---

Os programas dessa seção foram bem mais complexos e exploram mais a capacidade do computador.

Na próxima e última seção sobre programas, vamos ver programas mais complexos, como conjectura de Collatz, bubble sort e verificar se um número $N$ é primo ou não.