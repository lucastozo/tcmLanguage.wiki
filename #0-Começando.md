## Introdução

A linguagem Puck é uma linguagem interpretada que, lê código e traduz para uma linguagem intermediária, onde uma máquina virtual 8-bit consegue executar as instruções, tal como Java ou C#. Ela é uma linguagem bem verbosa e similar ao que seria assembly, com relativamente pouco syntatic sugar e ajudas do lexer/parser.

## Começando

Para começar, você precisará **baixar o programa interpretador** para rodar os programas Puck. Há uma versão para Windows e outra versão para Linux.
Você pode encontrar a **página de download** clicando [aqui](https://github.com/lucastozo/Puck/releases/latest). Baixe a versão compatível com o sistema operacional que você estiver usando e salve em algum diretório de sua preferência.

> Caso você esteja utilizando Linux, lembre-se de abrir um terminal no mesmo diretório que você salvou o interpretador e execute o comando `chmod +x PuckInterpreter-linux`.

A partir daqui nessa página, irei utilizar a sintaxe de comandos em Linux, utilizando o nome `PuckInterpreter-linux`. Se você estiver em Windows, apenas interprete como `PuckInterpreter-win`. Além disso, para executar o programa iremos precisar referenciar o diretório atual. No Linux, isso é feito usando o prefixo `./`, enquanto em Windows usando CMD, o prefixo é `.\` (Com contrabarra).

Abra um terminal no mesmo diretório onde você salvou o interpretador, e execute o comando `./PuckInterpreter-linux`. Se tudo deu certo, você deve ver uma mensagem indicando a forma correta de iniciar o interpretador, junto com algumas opções listadas. Você pode executar o comando `./PuckInterpreter-linux -v` para verificar a versão do interpretador.

<details>
<summary>Como abrir um terminal no diretório atual em Windows</summary>
No Explorador de Arquivos, navegue até o diretório em que você salvou o interpretador, Aprte Ctrl+L para focar na barra de endereço, e então digite `cmd` e pressione Enter.
</details>

O interpretador diz que **requer um arquivo passado como parâmetro**, esse arquivo é o código do programa que você desenvolverá. Vamos desenvolver um programa para testar se tudo está funcionando.

Crie um arquivo de texto no mesmo diretório. Nesse arquivo, escreva o seguinte comando:

```
println "Meu primeiro programa"
```

E então, salve o arquivo com o nome que você preferir, para fins de demonstração, irei nomeá-lo de `programa.txt`.

Vamos chamar o interpretador novamente, dessa vez, com o comando `./PuckInterpreter-linux programa.txt`. Você deverá ver impresso na tela a frase "Meu primeiro programa".

<img width="987" height="59" alt="demo" src="https://github.com/user-attachments/assets/42a00d2a-41df-47c2-a835-930970d5eab3" />

Se tudo deu certo até aqui, você está **pronto para continuar** e escrever qualquer programa.

> Uma observação importante é que, não importa o nome ou extensão do arquivo que será passado ao interpretador. Você pode nomeá-lo de qualquer coisa e trocar a extensão para qualquer coisa, ou até mesmo não definir nenhuma extensão. O interpretador apenas lê o texto dentro do arquivo, então não importa o nome/extensão. Você pode até mesmo passar literalmente qualquer arquivo, como um PDF para ser executado, no entanto, como o PDF obviamente não está em um formato esperado pelo interpretador, algum erro irá ocorrer. Alternativamente, você pode renomear o `programa.txt` para `programa.pdf`, como o conteúdo ainda é o mesmo, o programa será executado sem nenhum problema, mesmo com uma extensão "errada".