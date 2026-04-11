## Instruções de Sistema

Instruções de sistema é o nome dado a algumas instruções especiais que realizam ações que o programador normalmente não tem acesso utilizando instruções comuns. Elas seguem uma sintaxe simples, geralmente sendo apenas uma palavra.

### Lista de instruções de sistema

- `HALT`, interrompe o programa.
- `WAIT {ms} {multiplicador}`, pausa a execução do programa por `{ms} * {multiplicador}` milissegundos.
- `CLEAR`, limpa o terminal do usuário.
- `RETURN`*, move o elemento no topo da pilha de chamada para o contador de programa, usado no fim de subrotinas.
- `END IF`*, sinaliza ao interpretador o fim de um bloco condicional.

> *Essas instruções de sistema não devem ser usadas separadamente/avulsamente.

#### Exemplo

```
PRINT 1
GOTO minhaFuncao
PRINT 2
HALT

subroutine minhaFuncao
WAIT 100 10
CLEAR
WAIT 100 10
RETURN
```