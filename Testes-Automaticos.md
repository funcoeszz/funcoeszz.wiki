# A suite de testes das Funções ZZ

Dentro da [pasta 'testador'](http://code.google.com/p/funcoeszz/source/browse/trunk/testador/) encontra-se a suite de testes, que faz uma bateria de testes em várias funções para conferir se elas estão funcionando como deveriam.

## Como rodar os testes

No arquivo [testador/LEIAME](http://code.google.com/p/funcoeszz/source/browse/trunk/testador/LEIAME) há instruções de como executar os testes. Em resumo, basta chamar o script {{{run}}} e observar o resultado. Se houver algum erro, ele será mostrado.

    testador/run
    testador/internet/run

Em caso de erro, avise-nos lá no [grupo zztabtab](http://funcoeszz.net/forum.html).

## Como funcionam os testes

Leia o cabeçalho dos seguintes arquivos para saber mais sobre os testes e seus arquivos:

- [testador/run](http://code.google.com/p/funcoeszz/source/browse/trunk/testador/run): testes em funções que não usam internet
- [testador/internet/run](http://code.google.com/p/funcoeszz/source/browse/trunk/testador/internet/run): testes em funções que usam a internet

## Como adicionar um teste novo

Você pode adicionar um teste novo para uma função que ainda não está sendo testada, ou ainda melhorar/ampliar os testes já existentes.

Primeiro, veja o tópico anterior e leia o cabeçalho dos arquivos {{{run}}}.

Já entendeu como os testes funcionam? Ótimo, então agora basta criar um novo. Se sua função faz uso da internet, lembre-se que o teste deve ficar dentro da pasta {{{internet}}}.

Procure nos testes já existentes alguma função que seja parecida com a sua, para poder copiar e não fazer tudo do zero.

Em caso de dúvida, pergunte lá no [grupo zztabtab](http://funcoeszz.net/forum.html).