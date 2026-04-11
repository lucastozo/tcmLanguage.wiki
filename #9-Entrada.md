## Entrada

Existem dois modos de leitura para obter entrada do usuário no seu programa: numérico e string.

### Numérico

Para obter valores numéricos a diretiva `string_input` deve estar **desabilitada**. Você pode desabilitá-la usando o comando `#pragma string_input false`.

> A diretiva `string_input` é desabilitada por padrão, portanto, você pode ignorar esse comando caso não tenha habilitado essa diretiva antes.

Use a instrução `COPY INPUT α` para armazenar em `α` o que o usuário digitar.

#### Exemplo

```
#pragma string_input false
print "Digite sua idade: "
copy input reg0
print "Entendi! Sua idade é "
print reg0
```

### String

Para ler textos, a diretiva `string_input` deve estar **habilitada**. Você pode habilitá-la usando o comando `#pragma string_input true`.

Diferentemente de ler um valor numérico, aqui, a keyword `INPUT` irá retornar o tamanho da string digitada pelo usuário.

Para acessar o texto digitado pelo usuário, você deverá usar a área de armazenamento `INPUT_RAM`, que é um vetor, onde cada posição irá conter o código numérico do caractere.

> O vetor `INPUT_RAM` é preenchido com o valor padrão 0, portanto, você pode interpretar o 0 como sinalização de fim de string.

#### Exemplo

```
#pragma string_input true
print "Digite seu nome: "
copy input reg0

print "Entendi! Seu nome é "

#pragma char true
label flush_input ; Percorrer o INPUT_RAM para exibir cada caractere
print input_ram
add cursor 1 cursor
if cursor <= reg0 then
    goto flush_input
end if
#pragma char false
```

Note que, precisamos habilitar a diretiva `char` para que o interpretador exiba os códigos númericos como caracteres. Do contrário, veríamos apenas os números que representam cada letra.

Uma observação importante é que, cada vez que a entrada do usuário é obtida, o vetor `INPUT_RAM` é limpo, ou seja, você não precisa se preocupar em ter strings se sobrescrevendo na memória.

#### Possíveis erros

- Input exceeded maximum length of 254 bytes - enviar uma entrada contendo mais do que 254 caracteres.
- Input contains a character out of range (0-255) - enviar uma entrada contendo caracteres cujo código seja maior do que 255 (como emojis) causa erro.