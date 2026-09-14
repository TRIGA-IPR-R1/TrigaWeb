# TrigaWeb

Portal HTTP do sistema de aquisição de dados do Reator Nuclear TRIGA
IPR-R1. Na porta 80 o Apache entrega esta página e encaminha o visualizador
e a documentação para os serviços locais.

## Rotas

| URL | Destino |
| --- | --- |
| `/` | `index.html` deste repositório |
| `/Viewer/` | TrigaViewer em `127.0.0.1:8081` |
| `/Docs/TrigaServer/` | documentação HTML do TrigaServer em `127.0.0.1:8080` |

Funciona pelo nome `triga.cdtn.br` e pelo endereço IP da máquina
(`10.23.3.25`).

O TrigaViewer e o TrigaServer continuam escutando nas portas 8081 e 8080;
este pacote só publica esses serviços atrás do Apache.

## Pacote Debian

Na raiz do repositório:

```bash
dpkg-buildpackage -us -uc -b
sudo apt install ../trigaweb_1.0.0_all.deb
```

O pacote depende do `apache2`, instala o site `trigaweb`, habilita
`proxy`/`proxy_http` e desativa o `000-default` para o VirtualHost ser o
padrão (necessário para o acesso pelo IP).

Detalhes em `debian/README.md`.

## Licença

GNU Affero General Public License versão 3 (AGPL-3). Veja o arquivo
LICENSE.
Copyright (C) 2026 Thalles Campagnani
