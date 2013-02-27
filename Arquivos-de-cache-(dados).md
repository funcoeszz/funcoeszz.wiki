Se a sua função busca dados em algum site da internet, e estes dados são sempre os mesmos, ou mudam com pouca frequência, faça um cache local destes dados. Assim você evitar desperdício de banda e a sua função terá um resultado imediato, sem espera.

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
