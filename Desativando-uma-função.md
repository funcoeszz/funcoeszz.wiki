Desativando uma função
======================

Algumas funções param de funcionar com o tempo, geralmente porque o site original mudou ou algum link deixou de funcionar. Se ninguém encontra uma solução para o não funcionamento correto da função, ela tem de ser desativada e movida para a pasta [/master/off](../tree/master/off).

Para desativar uma função, faça da seguinte forma:


1) Atualize os cabeçalhos
-------------------------

Edite o cabeçalho da função a ser desativada, incluindo uma linha que explica o desligamento. Exemplo:

    # DESATIVADA: 2014-09-01 Site em modo estático. Ver Issue #XXX

2) Faça o commit das mudanças
-----------------------------

Faça o commit da edição do cabeçalho. Na mensagem de log, deixe claro que a função foi desativada:

    zzfoobar: Desativada - Site em modo estático e URL de busca inexistente.


3) Mova o arquivo para a pasta off
---------------------------------_

Mova o arquivo para a pasta off, fazendo assim com que esteja desativada:

    cd zz
    git mv zzfoobar.sh ../off/

e faça o commit desta mudança

    git commit -m "zzfoobar: Desativada - parte 2."

Este commit em duas partes, de primeiro submeter as mudanças no código, e só depois mover o arquivo, é necessário para que o git não se perca. Se fizer tudo de uma vez é possível que o git não reconheça o conteúdo novo e ache que é um arquivo novo. Então ele irá apagar o arquivo `zz/foobar.sh` antigo e criar um arquivo novo `off/foobar.sh`, perdendo todo o histórico (`git log`).

