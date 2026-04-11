## Condicionais

Você pode utilizar condicionais nos seus programas para executar instruções quando uma condição específica for atendida.

### Sintaxe

As condições podem ser testadas com qualquer área de armazenamento ou números literais, a sintaxe segue o formato: 

```IF α λ β THEN```

Onde λ é um operador relacional, que pode ser um dos seguintes itens:

- `=`: Compara se `α` é igual a `β`.
- `!=`: Compara se `α` é diferente de `β`.
- `>`: Compara se `α` é maior que `β`.
- `<`: Compara se `α` é menor que `β`.
- `>=`: Compara se `α` é maior ou igual a `β`.
- `<=`: Compara se `α` é menor ou igual a `β`.

É obrigatório a utilização do comando `END IF` para delimitar o fim das instruções que serão executadas, caso a condição seja verdadeira.

#### Exemplo

```
if 1 > 0 then
    print "Essa condição é verdadeira!"
end if

; É possível adicionar múltiplas instruções no bloco condicional:
copy 1 reg0
if reg0 > reg1 then
    mul reg0 50 reg2
    inc reg0
end if

; Também é possível compactar tudo em uma mesma linha:
if 0 = reg1 then : print "If compactado!" : end if
```

#### Possíveis erros:

- Mismatched IF/END IF blocks. - Quantidade diferente de IF e END IF.