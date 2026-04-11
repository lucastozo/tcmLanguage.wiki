## Computador

O computador, ou máquina virtual, possui os seguintes **componentes**: 
- 30 registradores de uso geral que guardam valores de 1 byte,
- Ponteiro de memória de 1 byte usado para referenciar endereços na RAM,
- RAM com capacidade de 256 bytes,
- Pilha de chamada com capacidade de 256 bytes*,
- Pilha do programador com capacidade de 256 bytes,
- Contador de programa de 32 bits**,
- Saída, que guarda o último valor impresso*

> *Esses componentes não são diretamente acessíveis pelo programador e são reservados para operação interna da máquina durante a execução de programas.

> **O contador pode ser diretamente manipulado pelo programador, entretanto, é aconselhável não faze-lô explicitamente, isto será explicado mais tarde no manual.

Simplificando: o computador consegue apenas compreender **números naturais** até `255` de forma geral, e possui recursos **extremamente limitados**. Similar aos recursos de video-games do fim dos anos 70 como o Atari 2600. O foco não é fazer programas ultra complexos, mas sim se divertir, tanto para mim que fiz o interpretador e aprendi sobre arquitetura de computadores no processo, tanto para quem quiser programar usando essa máquina.

#### Instruções

> Você pode pular esta sub-seção, se desejar. Não se preocupe em entender 100% dos detalhes de como as instruções são processadas, pois isto é abstraído fortemente na linguagem.

As instruções que são entendidas por essa máquina sempre tem um **tamanho fixo de 4 bytes**, seguindo a seguinte ordem: Opcode, Operando 1, Operando 2, Destino.

Os 2 bits **mais significativos** do `Opcode` são usados para definir se os `Operandos` são componentes como registradores, ram, etc. Ou se são números literais. Quando o MSB é 1, o `Operando 1` é tratado como número literal, e quando o bit à direita do MSB é 1, o `Operando 2` é tratado como número literal. Se forem 0 eles são tratados como áreas de armazenamento (como registradores, por exemplo).

Portanto, você **poderia** escrever seu programa usando os bytes corretos diretamente, por exemplo, para realizar uma soma do registrador 0 com registrador 1 e armazenar em registrador 2, você poderia escrever diretamente: `0 0 1 2`. Note que `0` é o código para adição, como os dois bits superiores são 0, então ele trata os operandos como não-literais. O último operando (ou destino), é sempre tratado como "variável", obviamente.

Evidentemente **não é aconselhável escrever programas desta forma**, portanto não vou me aprofundar nos códigos para cada operação e os códigos de cada componente, pois esta não é uma boa forma de escrever programas.

#### Registradores

Você pode pensar nos **registradores** como **variáveis globais**. Elas guardam valores inteiros que variam de 0 até 255, e podem ser acessadas a qualquer momento no programa.

Os registradores no programa sempre são referenciados usando o **prefixo** `REG`, seguido do número identificador do registrador. Os identificadores começam a partir do número `0` e vão até `29`.

Por exemplo, para referenciar o registrador 16, você deve escrever no programa `REG16`, note que este seria o décimo sétimo registrador, pois **a contagem começa a partir de zero**.

#### RAM e Cursor

A capacidade da RAM de 256 bytes é maior do que a quantidade de registradores, no entanto, **apenas um valor da memória pode ser obtido por vez**. Para referenciar a RAM em um programa, você deve escrever a palavra `RAM`.

Para definir qual posição da memória será realizado a leitura/escrita, é utilizado o `CURSOR`. Você pode pensar nesse componente como um registrador, que também guarda um valor de 1 byte. Quando você faz um acesso a memória RAM, você estará referenciando a posição de memória para qual aponta o cursor.

Para fazer um paralelo com outras linguagens de programação, essa funcionalidade pode ser vista como sempre que a RAM for referenciada, o que será obtido será RAM[CURSOR].

Por exemplo, para ler/escrever o 42º valor da memória RAM (ou você pode pensar como o valor armazenado no endereço 42), primeiro armazene `42` em `CURSOR`, e, então, acesse a memória utilizando `RAM`.

#### Pilha do programador

Esse componente **funciona como uma pilha comum**, que possui a propriedade LIFO (_last in, first out_). Quando você enviar um valor para a pilha, ele será adicionado ao topo, e sempre que você realizar uma leitura da pilha, o valor no topo será devolvido.

Para referenciar essa pilha em programas, utilize a palavra `STACK`.

#### Contador de programa

Esse componente armazena valores de 32-bits e é ele que decide qual a próxima instrução a ser executada. Isso é útil para pular instruções ou realizar loops. Embora possa ser diretamente manipulado pelo programador, é aconselhável que isso seja feito somente através de uso de `GOTO`. Isto será explicado na página 8.

Para referenciar o contador de programa, utilize a palavra `COUNTER`.

## Guia para continuar lendo o manual

A partir de agora, algumas **notações** serão utilizadas no manual para evitar explicações repetidas a cada aparição.

- O termo "área de armazenamento" será comumente utilizado para se referir a qualquer lugar da máquina virtual onde é possível que o programador envie valores para serem armazenados, ou seja, registradores, pilha, memória RAM, etc.
- A notação $R_n$ será utilizada para referenciar o n-ésimo registrador. Por exemplo, para referenciar o registrador 18, será utilizada a notação $R_{18}$,
- As letras gregas α e β serão utilizadas para apelidar tanto áreas de armazenamento quanto números literais. Ou seja, quando você se deparar com estas letras gregas, entenda que ali pode ser substituído por qualquer área de armazenamento ou valor numérico,
- A letra grega λ será utilizada para apelidar qualquer operação envolvendo α e/ou β. Quando se deparar com este símbolo, entenda que ali pode ser qualquer operação da linguagem como soma, subtração, etc,
- A letra grega δ será utilizada para apelidar alguma área de armazenamento que será usada para armazenar o valor de algum cálculo λ envolvendo α e β.