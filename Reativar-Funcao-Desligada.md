Como reativar uma função desligada (pasta off)
==============================================

Algumas funções param de funcionar com o tempo, geralmente porque o site original mudou. Se ninguém encontra um site novo, ou algum outro problema impede que a função funcione, ela é desativada e colocada na pasta [/master/off](../tree/master/off).

Se você quer reativar alguma função que hoje está desativada, faça assim:


1) Edite a função até ela funcionar
-----------------------------------

Ainda dentro da pasta `off/`, faça todas as correções necessárias para que a função volte a funcionar. Teste localmente:

```shell
cd off/              # entra na pasta
vi zzfoobar.sh       # edita
source zzfoobar.sh   # ativa as alterações
zzfoobar banana      # testa as alterações
```

Siga editando e testando até estar tudo 100%.

Parabéns, você ressuscitou uma função! :)

Agora precisamos fazer o processo burocrático para que a função seja encaminhada corretamente de volta às ZZ.


2) Atualize os cabeçalhos
-------------------------

Remova a linha que explicava o desligamento. Exemplo:

    # DESATIVADA: 2008-03-01 Agora o site dos Correios usa AJAX :(

Aumente em uma unidade o número da versão:

    # Versão: 2

Caso você tenha usado alguma outra função ZZ no código novo, coloque-a na linha Requisitos:

    # Requisitos: zzminusculas zzsemacento

Confira se é preciso alterar mais alguma coisa no cabeçalho, como a descrição ou os exemplos.


3) Chame a Nanny!
-----------------

O script [util/nanny.sh](../tree/master/util/nanny.sh) faz diversas verificações nas funções, para assegurar que o cabeçalho está 100% correto, além de outras verificações de padronização e consistência.

É muito importante que sua função passe "ilesa" pela Nanny.

```
$ ./util/nanny.sh
----------------------------------------------------------------
* Funções que não são UTF-8
----------------------------------------------------------------
* Funções com nome estranho
----------------------------------------------------------------
* Funções com erro
----------------------------------------------------------------
* Funções cuja linha separadora é estranha
----------------------------------------------------------------
* Funções cujo início não é 'zznome ()\n'
----------------------------------------------------------------
* Funções que não terminam em '}'
----------------------------------------------------------------
* Funções que falta a quebra de linha na última linha
...
```

Esta é a saída desejada da Nanny: nenhum nome de função, somente o nome de cada teste que está sendo efetuado. Se a sua função tiver algum problema, ela aparecerá neste resultado. Aí você arruma e roda a Nanny de novo, até ela largar do teu pé :)

**IMPORTANTE:** O cabeçalho deve estar no formato correto porque outras ferramentas extraem dados dele: [Funções ZZ a la carte](http://funcoeszz.net/a-la-carte/), [lista das funções no website](http://funcoeszz.net/todas.html), e o próprio sistema interno de `--help` das funções.

Só passe para o próximo passo quando a função estiver 100% aprovada pela Nanny.


4) Faça o commit das mudanças
-----------------------------

Ainda com a função dentro da pasta `off`, faça o commit das suas mudanças no código.

Na mensagem de log, deixe claro que a função foi reativada:

    REATIVADA: zzfoobar
    Encontrei o site www.foobar.com que mostra as informações necessárias para…


5) Mova o arquivo para a pasta zz
---------------------------------

Agora sim, finalmente mova o arquivo para a pasta zz

    cd off
    git mv zzfoobar.sh ../zz/

e faça o commit desta mudança

    git commit -m "REATIVADA: zzfoobar, parte 2"

Este commit em duas partes, de primeiro submeter as mudanças no código, e só depois mover o arquivo, é necessário para que o git não se perca. Se fizer tudo de uma vez é possível que o git não reconheça o conteúdo novo e ache que é um arquivo novo. Então ele irá apagar o arquivo `off/foobar.sh` antigo e criar um arquivo novo `zz/foobar.sh`, perdendo todo o histórico (`git log`).


6) Sorria! :)
-------------

Terminou. Fácil, não?
