
## A ordem correta dos campos:

```
# ----------------------------------------------------------------------------
# Descrição em uma única linha.
# Linhas adicionais (opcionais de descrição).
#
# Uso: zznome [--foo] [arquivo(s)]
# Ex.: zznome --foo arquivo.xml
#      cat arquivo.xml | zznome
#
# Autor: Aurelio Jargas
# Desde: 2011-05-03
# Versão: 1
# Licença: GPL
# Requisitos: zzjuntalinhas
# ----------------------------------------------------------------------------
```

## Desde:

A data de criação da função. Formato internacional AAAA-MM-DD.


## Versão: o que colocar?

Somente números inteiros. Inicie em 1. Aumente de 1 em 1.

    # Versão: 1
    # Versão: 2
    # Versão: 3
    ...


## Versão: quando aumentar o número?

Quando você fizer alterações perceptíveis pelo usuário.

Só ajustar comentários ou renomear nomes de variáveis não requer um aumento de versão. Mas se você corrigir algum bug, adicionar funcionalidade ou modificar o comportamento da função, aumente a versão.

A ideia é que quando o usuário veja que há uma versão nova da função, tem que **valer a pena** baixar, pois houveram mudanças que podem afetá-lo.


## Requisitos: (opcional)

Somente adicione este campo se a sua função usar alguma outra função ZZ, que não seja as funções base `zztool` ou `zzzz`.

Se você utilizou várias, separe-as com um simples espaço em branco, sem vírgulas ou nenhum outro separador. Exemplo:

    # Requisitos: zzminusculas zzsemacento zzseq

Há o script [util/requisitos.sh](../blob/master/util/requisitos.sh) que detecta se há algo errado no campo Requisitos: se você esqueceu de colocar alguma zz, ou se alguma função listada ali não é mais utilizada.


## Nanny

Para conferir se está tudo certo com o seu cabeçalho, rode o script [util/nanny.sh](../blob/master/util/nanny.sh), que faz uma verificação completa e lhe avisará caso encontre algo errado.

