Ainda não tenho um Coding Style pronto, então vou colocando aqui algumas dicas que eu lembrar até que forme-se um guia legal.


## Não use shift N

Usar um valor numérico no shift não é portável. Então em vez disso:

    shift 2

faça isso:

    shift
    shift

## Sempre use aspas

No shell, se uma variável não está protegida por "aspas", são tentadas algumas expansões para casar nomes de arquivo. Isso é geralmente não desejado nas funções e pode abrir brechas de segurança. Acostume-se a sempre usar aspas ao redor de todas as variáveis e textos, mesmo que pareça desnecessário.

- Na dúvida se precisa de aspas ou não, coloque aspas.
- Ao redor de variáveis com conteúdo do usuário, coloque aspas: `foo="$1"`, `texto="$*"`
- Ao fazer um echo, coloque aspas: `echo "Erro número $n"`
- Se não tiver variáveis dentro, use aspas simples: `echo 'Erro número 123'`
