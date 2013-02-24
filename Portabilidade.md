De que adianta se empenhar em fazer uma função se ela funciona somente em sua máquina?

Tenha sempre em mente que há uma diversidade de sistemas e configurações, e quanto mais você **programar de maneira conservadora**, maiores as chances da sua função funcionar em vários sistemas: Linux, BSD, AIX, Mac OS X, Cygwin e tantos outros sabores de Unix.

Não use novidades, não use comandos ou opções recém-criados. Fique no arroz com feijão, mesmo que isso signifique usar comandos e pipes adicionais. **A portabilidade é mais importante que elegância e performance**. Aliás, performance e bash não combinam, nem perca tempo querendo "economizar" pipes, processos, memória, etc.


## Evite as opções GNU

Um erro comum é usar opções específicas da versão GNU nos comandos sed, grep, awk, find e amigos. Elas facilitam a sua vida, mas tornarão sua função incompatível com outros Unixes. Evite-as a todo custo.

Na dúvida se uma opção é específica da versão GNU, leia as man pages de outros Unixes. Por exemplo, procure na internet por `bsd man sed`.


## bash1, bash2, bash3, bashN

Há servidores por aí rodando versões bem antigas do bash, então não use aquela funcionalidade modernosa recém-implementada do bash4. Quanto menor a versão do bash que sua função funcionar, melhor.

Para manter compatibilidade com o bash1, você não pode usar: arrays, `==`, `i++`, `[[`, `${!var}`, `${var/isso/aquilo}`, `${var:1:3}`, `for(;;)`, `echo $'…'`, `comando < <(comando)`, entre outros.

Veja aqui uma lista completa de construções a se evitar: http://mywiki.wooledge.org/Bashism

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


## Comando echo

As opções `-n` e `-e` não são portáveis. Use o comando `printf` quando precisar delas.

```shell
echo -n 'foo'         # ERRADO
printf 'foo'          # CERTO

echo -e '\tfoo\nbar'     # ERRADO
printf '\tfoo\nbar\n'    # CERTO
```


## Comando grep

A opção `-q` não é portável. Em vez disso, redirecione para /dev/null:

```shell
grep -q "foo" arquivo.txt              # ERRADO
grep "foo" arquivo.txt > /dev/null     # CERTO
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