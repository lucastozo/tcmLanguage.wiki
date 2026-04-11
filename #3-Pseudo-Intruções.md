## Pseudo Intruções (Syntatic sugar)

Existe uma função no interpretador que automaticamente completa instruções, permitindo que você escreva instruções num formato diferente do que você viu na página anterior. Internamente, elas expandem para uma instrução completa, porém, este artifício facilita a vida do programador e permite a escrita de instruções mais simples e convenientes.

Algumas pseudo-instruções já foram citadas na página anterior, como as operações `SIN` e `COS`. A tabela abaixo demonstra as pseudo-instruções que não são apresentadas em nenhuma outra página deste manual:

| **Pseudo-Instrução** |          **Explicação**          | **Expande para** |
|:--------------------:|:--------------------------------:|:----------------:|
|         COPY         |   Copia o conteudo de α para β   |     ADD α 0 β    |
|          INC         | Armazena em α o resultado de α+1 |     ADD α 1 α    |
|          DEC         | Armazena em α o resultado de α-1 |     SUB α 1 α    |

Alternativamente, você poderia usar a forma expandida de cada uma dessas pseudo-instruções e o resultado seria o mesmo no fim das contas, porém elas foram feitas para facilitar o trabalho.

#### Exemplos

```
COPY 10 REG0 ; R0 = 10
COPY REG0 REG1 ; R1 = R0
INC REG1 ; R1 = R1+1
DEC REG0 ; R0 = R0-1
```