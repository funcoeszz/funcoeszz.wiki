De que adianta se empenhar em fazer uma função se ela funciona somente em sua máquina?

Tenha sempre em mente que há uma diversidade de sistemas e configurações, e quanto mais você **programar de maneira conservadora**, maiores as chances da sua função funcionar em vários sistemas: Linux, BSD, AIX, Mac OS X, Cygwin e tantos outros sabores de Unix.

Não use novidades, não use comandos ou opções recém-criados. Fique no arroz com feijão, mesmo que isso signifique usar comandos e pipes adicionais. **A portabilidade é mais importante que elegância e performance**. Aliás, performance e bash não combinam, nem perca tempo querendo "economizar" pipes, processos, memória, etc.


## Evite as opções GNU

Um erro comum é usar opções específicas da versão GNU nos comandos sed, grep, awk, find e amigos. Elas facilitam a sua vida, mas tornarão sua função incompatível com outros Unixes. Evite-as a todo custo.

Na dúvida se uma opção é específica da versão GNU, leia as man pages de outros Unixes. Por exemplo, procure na internet por `bsd man sed`.


## bash1, bash2, bash3, bashN

Há servidores por aí rodando versões bem antigas do bash, então não use aquela funcionalidade modernosa recém-implementada do bash4. Quanto menor a versão do bash que sua função funcionar, melhor.

Para manter compatibilidade com o bash1, você não pode usar: arrays, `==`, `i++`, `[[`, `${!var}`, `${var/isso/aquilo}`, `${var:1:3}`, `for(;;)`, `echo $'…'`, `comando < <(comando)`, entre outros.

Outra vantagem é que quanto mais conservador seu script, mais chances de ele funcionar em outros shells sem alteração. O Ubuntu por exemplo, instituiu o `dash` como shell padrão a partir da versão 8.04 LTS. Sua função funcionará tanto no bash quanto no dash se você evitar as funcionalidades mais modernas.

Veja aqui alguns exemplos do que evitar, para que sua função seja mais portável:

* https://wiki.ubuntu.com/DashAsBinSh
* http://mywiki.wooledge.org/Bashism


## Não use comandos específicos da plataforma

Evite ao máximo usar comandos específicos de um sistema operacional. Lembre-se que as funções rodam em Linux, Unix, Mac e até no Windows (via Cygwin).

Use os comandos padrão (sed, grep, find) que ela rodará em qualquer máquina. Porém atente que, mesmo nos comandos padrão, podem haver opções (geralmente GNU) que só funcionam no Linux mas não nos Unix. Seja conservador, usar a mais-nova-opção-bacanosa não é bom para a portabilidade.


## Não use shift N

Usar um valor numérico no shift não é portável. Então em vez disso:

    shift 2

faça isso:

    shift
    shift


## Comando paste e STDIN

O paste do BSD precisa do - no final para indicar que os dados serão lidos da STDIN:

    zzseq 5 | paste -s -d : -

No Linux o hífen final não é necessário, mas no BSD, é.


## Comando echo -e

A opção `-e` não é portável. Use o comando `printf` em seu lugar. Mas leia todo este tópico para entender que a mudança deve ser feita com critério.

```shell
echo -e '\tfoo\nbar'     # não portável
printf '\tfoo\nbar\n'    # RECOMENDADO (com ressalvas)
```

Note que o printf nunca quebra a linha no final, igual o echo. Então sempre é necessário dizer isso explicitamente, com o `\n` no final.

Os escapes reconhecidos por ambos são basicamente os mesmos (`\t`, `\n`, etc.), porém o printf reconhece escapes no formato `%char`, exemplos: `%s`, `%d`, `%x`, `%%`… Isso pode ser um problema caso o `%` faça parte do texto original do echo:

```
$ echo -e '%%%%'
%%%%
$ printf '%%%%'
%%
$ printf '10%'
-bash: printf: `%': missing format character
10
```

Então não troque echo por printf cegamente.

Principalmente se o texto a ser mostrado está dentro de uma variável que pode conter qualquer coisa. Se você não pode assegurar-se que um `%` não vai aparecer no texto, então continue com o `echo -e`. Caso contrário, prefira sempre o printf.

Exemplos seguros de uso do printf, é quando todo o texto é fixo (sem variáveis), ou caso o conteúdo da variável seja conhecido:

```shell
printf '-'                                   # OK
printf 'Carregando...'                       # OK
printf "O número $n é maior que 10.\n"       # OK
printf "São $hh horas e $mm minutos.\n"      # OK
printf "$texto_do_usuario"                   # NÃO — pode ter escapes ou %
```

## Comando echo -n

A opção `-n` não é portável. Porém simplesmente trocá-la por `printf` pode trazer resultados indesejados. Analise caso a caso se a troca é segura.

```shell
echo -n 'foo'         # não portável
printf 'foo'          # RECOMENDADO (com ressalvas)
```

Leia o tópico anterior sobre o `echo -e` para entender que o printf sempre expande escapes como `\n`, `\t`, `%s`, `%%`, entre vários outros. O `echo -n` não faz isso, então se você só trocar um por outro, irá obter resultados diferentes caso o texto a ser mostrado tenha um desses escapes, ou mesmo um simples %.

```shell
echo -n "$texto_do_usuario"      # mais seguro
printf "$texto_do_usuario"       # não recomendado, pode ter escapes ou %
```


## Comando grep

As opções `-q` e `-s` não são portáveis. Em vez disso, redirecione para /dev/null:

```shell
grep -q "foo" arquivo.txt                  # ERRADO
grep "foo" arquivo.txt > /dev/null         # CERTO

grep -s "foo" arquivo.txt                  # ERRADO
grep "foo" arquivo.txt 2> /dev/null        # CERTO

grep -qs "foo" arquivo.txt                 # ERRADO
grep "foo" arquivo.txt > /dev/null 2>&1    # CERTO
```

```shell
if grep -q "foo" arquivo.txt           # ERRADO
then
	echo "encontrei"
fi

if grep "foo" arquivo.txt > /dev/null  # CERTO
then
	echo "encontrei"
fi
```


## Comando fmt

Evite usá-lo em textos coloridos (com caracteres de controle), pois no BSD ele remove o caractere `Esc`. Veja um exemplo:

```
$ zzecho -f azul foo | fmt
[44mfoo[m
```


## Comando awk

O comando `switch` não é portável. Em seu lugar, use vários `if`.


## Comando sed

- Opção `-u` é uma extensão do GNU sed, não presente em outros seds. Não use.
- Opção `-i` não está presente em todos os seds. Não use.
- As opções `-r` (GNU) e `-E` (BSD) não são portáveis. Não use.
- O metacaractere `\?` não funciona no BSD sed. Use `\{0,1\}`.
- O metacaractere `\+` não funciona no BSD sed. Use `\{1,\}`.
- O metacaractere `\|` não funciona no BSD sed. Não use.
- Não use `\t`, insira um Tab literal.
- Não use `\n` para casar múltiplas linhas. Ele só é portável se antes você usou os comandos N ou G para criar múltiplas linhas dentro do PATTERN SPACE (raro).
- Não use `\n` na segunda parte do `s///` para inserir uma quebra de linha. Use uma quebra de linha literal, ou o comando G.

```shell
sed '
    # Pra colocar ============ embaixo da linha "título"

    # Usando \n, não é portável
    /título/ s/$/\n===============/

    # Usando quebra de linha literal, está OK
    /título/ s/$/\
===============/

    # Usando o comando i, está OK
    /título/ i\
===============

    # Usando o comando G, está OK
    /título/ G
'
```

- Dentro de um script sed, somente os comentários de linha inteira são portáveis. O de meia linha, não.

```shell
sed '

    # CERTO: Isso é um comentário portável
    s/isso/aquilo/

    s/aquilo/outro/  # ERRADO: comentário não-portável
'
```