# Guia de Configuração — Totem de Pagamento

Página estática (um único `index.html` autocontido, sem dependências externas) com as
instruções de personalização white-label do totem para os clientes: cores, imagens de
fundo (specs + área segura), logo, estrutura do `layout-config.json` e ativação por CNPJ.

Publicada via **GitHub Pages** na organização `duofy-solucoes` (mesmo modelo do
`status-trapezio`).

## Publicar no GitHub Pages

### Opção A — via `gh` CLI

```bash
cd totem-config-guide
gh repo create duofy-solucoes/totem-config --public --source=. --push
# habilita o Pages servindo a branch main na raiz:
gh api -X POST repos/duofy-solucoes/totem-config/pages -f "source[branch]=main" -f "source[path]=/"
```

Depois de ~1 min a página fica em:
**https://duofy-solucoes.github.io/totem-config/**

### Opção B — via web

1. Crie um repositório **público** em `duofy-solucoes` (ex.: `totem-config`).
2. Suba `index.html` e `.nojekyll` na branch `main` (raiz).
3. **Settings → Pages → Build and deployment → Source: Deploy from a branch**,
   branch `main`, pasta `/ (root)`. Salve.
4. Aguarde ~1 min → `https://duofy-solucoes.github.io/totem-config/`.

## Atualizar

Edite `index.html`, commit e push na `main`. O Pages republica automaticamente.

## Notas

- O `.nojekyll` evita o processamento Jekyll (serve os arquivos como estão).
- A página respeita tema claro/escuro do sistema e tem um botão de alternância próprio.
- Os valores de cor e o exemplo de `layout-config.json` são ilustrativos (marca Pax
  Nacional como demonstração); troque conforme o cliente/documentação oficial.
