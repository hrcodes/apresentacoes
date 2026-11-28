# Apresentações

Cada apresentação (ou cliente/tema) tem a sua própria subpasta. Quando você pedir para gerar uma apresentação, eu sigo este padrão:

1. **Se a subpasta já existe** (ex.: `DASA/`), leio o design system dela (cores, tipografia, componentes) e gero a apresentação seguindo esse padrão.
2. **Se a subpasta é nova e não tem padrão**, sugiro um design system de acordo com o tema, e você aprova ou ajusta antes de gerar.
3. **Se você mandar cores ou um design system na hora**, uso o que você mandou e salvo na subpasta, para a próxima vez.

## Estrutura de cada subpasta

```
<tema>/
  design-system.md   # cores, tipografia, componentes e regras visuais
  <data>-<assunto>/  # uma pasta por apresentação gerada (index.html + assets)
```

## Publicação (público)

Esta pasta é o repositório **público** [hrcodes/apresentacoes](https://github.com/hrcodes/apresentacoes),
publicado pelo GitHub Pages em **https://hrcodes.github.io/apresentacoes/**.
Tudo o que entra aqui fica público; não coloque dado pessoal nem segredo.

- Cada `index.html` vira um link: `https://hrcodes.github.io/apresentacoes/<caminho da pasta>/`.
- A página inicial (`index.html` na raiz) lista as apresentações e os jogos; acrescente um card ao publicar algo novo.
- Jogos ficam em `<tema>/jogos/<nome>/`, com link curto para QR code.
