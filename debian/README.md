# Empacotamento Debian do TrigaWeb

Este diretorio gera o pacote `.deb` do portal Apache. O VirtualHost de
referencia e o `triga.conf` na raiz do repositorio; o pacote instala-o
como `/etc/apache2/sites-available/trigaweb.conf`.

## O que o pacote instala

| Caminho | Origem |
| --- | --- |
| `/usr/share/trigaweb/` | `index.html` e `triga.svg` |
| `/etc/apache2/sites-available/trigaweb.conf` | `triga.conf` |

O `postinst` habilita os modulos `proxy`, `proxy_http` e `headers`, desativa o
site `000-default` (para o acesso pelo IP cair neste VirtualHost) e
ativa `trigaweb`.

Rotas:

| URL | Destino |
| --- | --- |
| `/` | `/usr/share/trigaweb/index.html` |
| `/Viewer/` | `http://127.0.0.1:8081/` (TrigaViewer) |
| `/Docs/TrigaServer/` | `http://127.0.0.1:8080/` (trigaserver-doc) |

## Dependencias de compilacao

```bash
sudo apt install build-essential debhelper devscripts dpkg-dev
```

No sistema que **instala** o pacote e preciso o `apache2`. O TrigaViewer
e o TrigaServer sao recomendações: sem eles `/Viewer/` e
`/Docs/TrigaServer/` devolvem 502.

## Como gerar o .deb

Na raiz do repositorio:

```bash
dpkg-buildpackage -us -uc -b
```

O arquivo fica um nivel acima:

```
../trigaweb_1.0.0_all.deb
```

## Como instalar

```bash
sudo dpkg -i ../trigaweb_1.0.0_all.deb
sudo apt-get install -f   # so se dpkg reclamar de dependencia
```

Conferir:

```bash
systemctl status apache2
apache2ctl -S
ss -lntp | grep ':80 '
```

O portal fica em `http://triga.cdtn.br/` ou `http://<ip-da-maquina>/`.

## Como desinstalar

```bash
sudo apt remove trigaweb
```

O arquivo `/etc/apache2/sites-available/trigaweb.conf` e tratado como
conffile: na remocao simples ele permanece; `apt purge trigaweb` pergunta
se deve apaga-lo.

## Versao

A versao do pacote esta em `debian/changelog` (primeira linha). Para um
novo release:

```bash
dch -i
```
