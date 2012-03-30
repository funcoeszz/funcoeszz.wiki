Ainda não tenho um Coding Style pronto, então vou colocando aqui algumas dicas que eu lembrar até que forme-se um guia legal.


## Não use shift N

Usar um valor numérico no shift não é portável. Então em vez disso:

    shift 2

faça isso:

    shift
    shift