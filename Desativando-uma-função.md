Desativando uma função
======================

Algumas funções param de funcionar com o tempo, geralmente porque o site original mudou ou algum link deixou de funcionar. Se ninguém encontra uma solução para o não funcionamento correto da função, ela tem de ser desativada e movida para a pasta [off/](../tree/master/off).

Para desativar uma função, faça da seguinte forma:


1) Atualize os cabeçalhos
-------------------------

Edite o cabeçalho da função a ser desativada, incluindo uma linha que explica o desligamento. Exemplo:

    # DESATIVADA: 2014-10-31 Site foi descontinuado (veja issue #123)


2) Mova o arquivo para a pasta off
----------------------------------

Mova o arquivo para a pasta `off/`, desativando de fato a função:

    git mv zz/zzfoobar.sh off/
    git add off/zzfoobar.sh

Caso exista (deveria!), mova também o arquivo de testes para a pasta `off/testador/`:

    git mv testador/zzfoobar.sh off/testador/
    

3) Faça o commit das mudanças
-----------------------------

Faça o commit das mudanças e na mensagem de log, deixe claro que a função foi desativada:

    git commit -m "zzfoobar: DESATIVADA, o site foi descontinuado (issue #123)"
