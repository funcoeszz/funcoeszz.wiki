## Build

Para buildar localmente, entre no repositório das Funções ZZ e execute:

```
docker build -t funcoeszz .
```

> Em todos os exemplos seguintes, vou usar essa imagem local `funcoeszz` em vez da oficial `funcoeszz/zz`.

O build oficial que vai para o Docker Hub em [funcoeszz/zz](https://hub.docker.com/r/funcoeszz/zz/) é feito de maneira automática. Veja as configurações do build lá no Docker Hub, em "Build Settings".

## Rodar uma função

O comando `funcoeszz` já é o comando padrão (entrypoint) do contêiner, então basta um `docker run` normal e lá no final coloque o nome da função (não precisa do prefixo `zz`) e seus argumentos.

```console
$ docker run --rm funcoeszz senha 30
pipj74x30fEbzbx0rcPEwukL2WKjCA
$
```

## Rodar outro comando dentro do contêiner

Como o entrypoint executa as Funções ZZ automaticamente, se você quiser executar outro comando, terá que defini-lo como o entrypoint.

```console
$ docker run --rm --entrypoint env funcoeszz
PATH=/app:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=9c0d2a9f277f
no_proxy=*.local, 169.254/16
ZZPATH=/app/funcoeszz
ZZDIR=/app/zz
ZZTMPDIR=/tmp
LC_ALL=C.UTF-8
TERM=xterm
PAGER=more
HOME=/root
$
```

## Entrar na shell do contêiner

Defina o Bash como entrypoint para entrar no contêiner. E não esqueça das opções adicionais `-it` para ganhar um terminal interativo.

```console
$ docker run --rm -it --entrypoint bash funcoeszz
root@d7aa3ce31d14:/app# 
```

## Executar a suíte de testes dentro do contêiner

A imagem conta apenas com as Funções ZZ em si, sem documentação nem a suíte de testes. Para que os testes apareçam no contêiner, você precisa rodá-lo mapeando a pasta `/app` dele para o repositório das Funções ZZ que você tem na tua máquina (opção `-v`).

Também é preciso estar na pasta `testador` para executar os testes (opção `-w`).

Além disso, certifique-se de ter o comando [clitest](https://github.com/aureliojargas/clitest) dentro da pasta `testador`. É ele quem executa os testes. Mais detalhes no arquivo [testador/README.md](https://github.com/funcoeszz/funcoeszz/blob/master/testador/README.md).

Com tudo isso acertado, basta chamar o script `run`:

```bash
# Executa o teste de uma única função
docker run --rm -w /app/testador --entrypoint ./run -v $PWD:/app/ funcoeszz zzcpf.sh

# Executa o teste de todas as funções
docker run --rm -w /app/testador --entrypoint ./run -v $PWD:/app/ funcoeszz
```