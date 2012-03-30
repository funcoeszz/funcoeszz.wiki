Ainda não tenho um Coding Style pronto, então vou colocando aqui algumas dicas que eu lembrar até que forme-se um guia legal.

## Interatividade zero

Não faça funções interativas. Todas as Funções ZZ devem funcionar sem necessitar de intervenção do usuário durante a execução.

Digitou o comando, obtém a resposta. E é isso.

## Não use comandos específicos da plataforma

Evite ao máximo usar comandos específicos de um sistema operacional. Lembre-se que as funções rodam em Linux, Unix, Mac e até no Windows (via Cygwin).

Use os comandos padrão (sed, grep, find) que ela rodará em qualquer máquina. Porém atente que, mesmo nos comandos padrão, podem haver opções (geralmente GNU) que só funcionam no Linux mas não nos Unix. Seja conservador, usar a mais-nova-opção-bacanosa não é bom para a portabilidade.

## Não use shift N

Usar um valor numérico no shift não é portável. Então em vez disso:

    shift 2

faça isso:

    shift
    shift

## Sempre use aspas

No shell, se uma variável não está protegida por "aspas", são tentadas algumas expansões para casar nomes de arquivo. Isso é geralmente não desejado nas funções e pode abrir brechas de segurança. Por exemplo, você faz uma função como a zzcarnaval que espera receber um ano, e o usuário informa `*.txt`.

Ou ainda, hoje aquela variável recebe apenas uma palavra, então não é preciso colocar aspas nela. Mas e se amanhã você muda a função e ela começa a receber duas ou mais palavras? Vai quebrar se não tiver aspas.

Acostume-se a sempre usar aspas ao redor de todas as variáveis e textos, mesmo que pareça desnecessário. Sua vida fica mais tranquila, e é mais seguro.

- Na dúvida se precisa de aspas ou não, coloque aspas.
- Ao redor de variáveis com conteúdo do usuário, coloque aspas: `foo="$1"`, `texto="$*"`
- Ao fazer um echo, coloque aspas: `echo "Erro número $n"`
- Se não tiver variáveis dentro, use aspas simples: `echo 'Erro número 123'`