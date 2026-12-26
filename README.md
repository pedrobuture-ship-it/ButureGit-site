# ButureGit-site

O site do [ButureGit](https://github.com/pedrobuture-ship-it/ButureGit), em português (`/`) e inglês (`/en/`).

Aqui só fica o site **já montado**, em `publico/`. O código-fonte está no repositório do app, na pasta `site/`;
para atualizar, lá: `./scripts/publicar-site.sh ../ButureGit-site`. Não edite `publico/` à mão.

## Cloudflare

- **Workers** (Import a repository): nome do projeto `buturegit-site`, comando de build vazio, comando de publicação
  `npx wrangler deploy` (o padrão).
- **Pages** (Connect to Git): preset `None`, comando de build `exit 0`, pasta de saída `publico`.

## Licença

[PolyForm Noncommercial 1.0.0](LICENSE.md). A fonte Selawik segue a [licença dela](LICENSE-Selawik.txt).
