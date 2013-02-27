Se a sua função busca dados em algum site da internet, e estes dados são sempre os mesmos, ou mudam com pouca frequência, faça uma cópia local (cache) destes dados. Assim você evita desperdício de banda e a sua função terá um resultado imediato, sem espera.

Inspire-se nas funções que já usam cache
----------------------------------------

```
$ grep ZZTMP zz/* | grep cache
zz/zzcidade.sh:      local cache="$ZZTMP.cidade"
zz/zzdominiopais.sh: local cache="$ZZTMP.dominiopais"
zz/zzhoracerta.sh:   local cache="$ZZTMP.horacerta"
zz/zzhowto.sh:       local cache="$ZZTMP.howto"
zz/zzjquery.sh:      local cache="$ZZTMP.jquery"
zz/zzlocale.sh:      local cache="$ZZTMP.locale"
zz/zznatal.sh:       local cache="$ZZTMP.natal"
zz/zzpronuncia.sh:   local cache="$ZZTMP.$palavra.wav"
zz/zzramones.sh:     local cache="$ZZTMP.ramones"
zz/zztempo.sh:       local cache_paises="$ZZTMP.tempo"
zz/zztempo.sh:       local cache_localidades="$ZZTMP.tempo"
```

Links:

* [zzcidade](../blob/master/zz/zzcidade.sh)
* [zzdominiopais](../blob/master/zz/zzdominiopais.sh)
* [zzhoracerta](../blob/master/zz/zzhoracerta.sh)
* [zzhowto](../blob/master/zz/zzhowto.sh)
* [zzjquery](../blob/master/zz/zzjquery.sh)
* [zzlocale](../blob/master/zz/zzlocale.sh)
* [zznatal](../blob/master/zz/zznatal.sh)
* [zzpronuncia](../blob/master/zz/zzpronuncia.sh)
* [zzramones](../blob/master/zz/zzramones.sh)
* [zztempo](../blob/master/zz/zztempo.sh)


A estrutura é padrão
--------------------

Veja o código completo da [zznatal](../blob/master/zz/zznatal.sh), que é bem simples. O procedimento de cache está bem claro: a função sempre consulta o arquivo local `$cache`. Caso ele não exista, será criado com o conteúdo do site, já filtrado.

```shell
zznatal ()
{
	local url='http://www.vidanet.org.br/mensagens/feliz-natal-em-varios-idiomas'
	local cache="$ZZTMP.natal"
	local padrao=$1

	# Se o cache está vazio, baixa listagem da Internet
	if ! test -s "$cache"
	then
		$ZZWWWDUMP "$url" | sed '
			1,10d
			77,179d
			s/^  *//
			s/^(/Chinês  &/
			s/  */: /' > "$cache"
	fi

	# Mostra uma linha qualquer (com o padrão, se informado)
	echo -n '"Feliz Natal" em '
	zzlinha -t "${padrao:-.}" "$cache"
}
```

Primeiro a variável local `cache` é definida no início, usando a variável `$ZZTMP`. Saiba mais sobre esta variável ZZTMP no [wiki Arquivos Temporários](Arquivos-Temporarios).

Os dados (as frases em várias línguas) não mudam, são sempre os mesmos. Então é seguro criar um arquivo temporário sem o PID (`$$`) no nome do arquivo. Todos os usuários da máquina podem usufruir do mesmo cache.

O maior bloco de código no meio da função é o que vai baixar os dados para o arquivo local na primeira vez que a função for chamada. Você pode copiar/colar este código para sua função e só mudar o `sed`, para fazer seu próprio filtro.

Uma vez baixados os dados, agora cada vez que você chamar esta função, o resultado será imediato, pois ela não irá novamente baixar tudo da internet. Já está lá guardado no arquivo `$ZZTMP.natal`.

Sempre use aspas
----------------

Sempre use aspas ao redor da variável que guarda o arquivo de cache (`$cache` no exemplo), pois é possível que haja espaços em branco em seu caminho completo. Saiba mais no [wiki Arquivos Temporários](Arquivos-Temporarios).
