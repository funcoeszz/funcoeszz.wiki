A suíte de testes das Funções ZZ
================================

Dentro da [pasta 'testador'](../tree/master/testador/) encontra-se a suíte de testes, que faz uma bateria de testes em várias funções para conferir se elas estão funcionando como deveriam.


Como rodar os testes
--------------------

No arquivo [testador/LEIAME](../tree/master/testador/LEIAME) há instruções de como executar os testes. Em resumo, basta chamar o script `run` e observar o resultado. Se houver algum erro, ele será mostrado.

    testador/run
    testador/internet/run

Em caso de erro, [cadastre um ticket](../issues) avisando do problema.


Como funcionam os testes
------------------------

Leia o cabeçalho dos seguintes arquivos para saber mais sobre os testes e seus arquivos:

- [testador/run](../tree/master/testador/run): testes em funções que não usam internet
- [testador/internet/run](../tree/master/testador/internet/run): testes em funções que usam a internet


Como adicionar um teste novo
----------------------------

Você pode adicionar um teste novo para uma função que ainda não está sendo testada, ou ainda melhorar/ampliar os testes já existentes.

Primeiro, veja o tópico anterior e leia o cabeçalho dos arquivos `run`.

Já entendeu como os testes funcionam? Ótimo, então agora basta criar um novo. Se sua função faz uso da internet, lembre-se que o teste deve ficar dentro da pasta `internet`.

Procure nos testes já existentes alguma função que seja parecida com a sua, para poder copiar e não fazer tudo do zero.

Em caso de dúvida, pergunte lá no [grupo zztabtab](http://funcoeszz.net/forum.html) ou para o [@oreio](http://twitter.com/oreio).


Script independente para testes
-------------------------------

Você também pode simplesmente criar um script independente (sem integração com o testador) para testar a função. Basta que o script não retorne nada quando a função estiver 100% ok e mostre as mensagens de erro quando encontrar problemas.

O ideal seria integrar ao testador, mas é melhor **algum** teste, mesmo que não integrado, do que **nenhum** teste.
