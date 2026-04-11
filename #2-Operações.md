## Operações

A linguagem usa o formato de instrução de **3 operandos**, com o último operando sendo o **destino** do resultado produzido pelo opcode junto com os dois primeiros operandos.

Formato: `λ α β δ`

`λ` é a operação que será aplicada nos operandos `α` e `β`. Após o resultado ser calculado, ele é **armazenado** no operando de destino `δ`. Vamos ver um exemplo:

`ADD 8 4 REG0`

Essa instrução tem o opcode `ADD`, primeiro operando `8` e segundo operando `4`, e o operando de destino é `REG0` (Registrador $R_0$). Ela calcula a expressão `8+4` e armazena em $R_0$.

O primeiro operando deve ser uma operação existente no computador. O computador contém as seguintes operações disponíveis*:

| Opcode |                       Explicação                      |
|:------:|:-----------------------------------------------------:|
|   ADD  |                                                       |
|   SUB  |                                                       |
|   AND  |                                                       |
|   OR   |                                                       |
|   XOR  |                                                       |
|   MUL  |                                                       |
|   DIV  |                                                       |
|   MOD  |                                                       |
|   SHL  | Move logicamente os bits de α para a esquerda β vezes |
|   SHR  |  Move logicamente os bits de α para a direita β vezes |
|   ROL  |     Rotaciona os bits de α para a esquerda β vezes    |
|   ROR  |     Rotaciona os bits de α para a direita β vezes     |
|   POW  |                      Eleva α à β                      |
|   NRT  |                      Raiz β de α                      |
|  SIN** |                       Seno de α                       |
|  COS** |                      Cosseno de α                     |

> *Na verdade, o computador possui mais opcodes, no entanto, alguns deles não são interessantes de serem exibidos ao programador, pois eles funcionam de maneira diferente e existem maneiras melhores de serem utilizados (syntatic sugar) do que o jeito tradicional mostrado nessa seção.

> **Essas operações possuem syntatic sugar para permitir apenas a utilização do operando α, ignorando completamente β. Além disso, elas se baseiam em ângulos 8-bit, ou seja um circulo completo vai de 0 a 255, quanto mais próximo de 0, mais perto está do que seria -1 na vida real, e quanto mais próximo de 255, mais perto está do que seria +1 na vida real, sendo 128 o meio do caminho (zero).

Os operandos α, β e δ (últimas três posições) são números literais **ou** áreas de armazenamento do computador, As áreas de armazenamento disponíveis são as seguintes:

* REG0, REG1, REG2, ..., REG29
* CURSOR
* COUNTER
* OUTPUT/OUTPUTLN (apenas escrita)
* STACK
* INPUT (apenas leitura)
* RAM
* INPUT_RAM (apenas leitura)

> "apenas leitura" implica que a área de armazenamento em questão pode ser usada apenas na posição de operando de destino δ (último operando), enquanto "apenas escrita" implica que pode ser usado apenas nas posições α e β.

Em vez de usar uma área de armazenamento, você pode usar um número literal/imediato na operação, basta apenas inserir o número que deseja utilizar. Se quiser usar uma área de armazenamento, use o nome.

#### Exemplos

O código abaixo demonstra alguns exemplos de operações.

```
ADD 1 1 REG0 ; REG0 = 1+1
MUL REG0 REG0 REG0 ; REG0 = REG0^2

XOR REG15 20 REG12

ADD 50 50 OUTPUTLN ; Imprime 100. Leia seção Saída para mais informações

DIV 10 INPUT OUTPUT ; Imprime 10/input. Leia seção Entrada para mais informações

SHR 64 1 RAM ; RAM[CURSOR] = 64 >> 1. Leia seção Computador para mais informações
```
