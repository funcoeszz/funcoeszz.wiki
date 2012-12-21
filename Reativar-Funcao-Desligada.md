Como reativar uma função desligada (pasta off)
==============================================

Algumas funções param de funcionar com o tempo, geralmente porque o site original mudou. Se ninguém encontra um site novo, ou algum outro problema impede que a função funcione, ela é desativada e colocada na pasta [/master/off](https://github.com/aureliojargas/funcoeszz/tree/master/off).

Se você quer reativar alguma função que hoje está desativada, faça assim:


1) Mova a função para a pasta zz
--------------------------------

O primeiro passo é mover a função da pasta /master/off para a pasta [/master/zz](https://github.com/aureliojargas/funcoeszz/tree/master/zz), que guarda as funções ativas.

    git mv off/zzfoobar zz/zzfoobar

**ATENÇÃO:** Use sempre o `git mv` e não o comando `mv` normal, para preservar o histórico de mudanças do arquivo.


2) Apague a mensagem de desligamento
------------------------------------

Agora edite a função, que já está no local correto (pasta zz) e apague a linha com a mensagem que explica porque a função foi desativada. É uma linha parecida com esta:

    # DESATIVADA: 2008-03-01 Agora o site dos Correios usa AJAX :(


3) Edite a função até ela funcionar de novo :)
----------------------------------------------

Agora é contigo, faça as correções necessárias para que a função volte a funcionar. Quando estiver tudo OK, pode fazer o commit.

Na mensagem de log, deixe claro que a função foi reativada:

    zzfoobar REATIVADA
    Encontrei o site www.foobar.com que mostra as informações...
