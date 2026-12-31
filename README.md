# DG Montador — Landing Page

Landing page estática de Daniel Gilberto / DG Montador para montagem, desmontagem, manutenção de móveis e marcenaria em Curitiba, São José dos Pinhais e Pinhais.

## Stack

- HTML5, CSS e JavaScript inline, sem dependências de build.
- Imagens WebP otimizadas em `assets/`.
- Deploy estático na Vercel.
- Domínio de produção: `https://dgmontador.grupows.com/`.

## Estrutura

- `index.html`: página completa, metadados, JSON-LD, CTAs e carrossel de avaliações.
- `assets/`: hero responsivo, fotos da galeria, OG image, favicons e logo otimizada.
- `vercel.json`: configuração de deploy estático, URLs limpas e headers de cache/segurança.
- `.vercelignore`: evita o envio dos arquivos originais pesados para o deploy.
- `robots.txt` e `sitemap.xml`: arquivos de SEO para o domínio de produção.

## Rodar localmente

Na pasta do projeto:

```powershell
python -m http.server 3000
```

Abra `http://localhost:3000`.

Também é possível abrir `index.html` diretamente no navegador, mas o servidor local reproduz melhor o comportamento de URLs, cache e headers da Vercel.

## Deploy na Vercel

1. Acesse https://vercel.com e faça login com a conta `wscariott1988`.
2. Clique em **Add New** → **Project**.
3. Importe o repositório `wscariott1988/dg_daniel_montador_curitiba`.
4. Configure:
   - Framework Preset: **Other**
   - Root Directory: **deixe vazio** (raiz do repositório)
   - Build Command: **deixe vazio**
   - Output Directory: **deixe vazio**
   - Install Command: **deixe vazio**
5. Clique em **Deploy**.
6. Após o primeiro deploy, vá em **Project Settings → Domains** e adicione `dgmontador.grupows.com`.
7. Confirme que o DNS está apontando para a Vercel e que o HTTPS está ativo.
8. Restrinja o domínio de preview ou mantenha-o, conforme a preferência de SEO.

Alternativa por CLI:

```powershell
npm install -g vercel
vercel login
vercel --prod
```

## Domínio e URLs canônicas

A URL canônica de SEO é `https://dgmontador.grupows.com/`.

Enquanto o DNS desse domínio não estiver apontando para a Vercel, os metadados sociais (`og:url`, `og:image`, `og:image:secure_url`, `twitter:image` e `image` do JSON-LD) usam a URL pública `https://dg-montador-curitiba.vercel.app/` para que o preview funcione no WhatsApp e no Facebook.

Quando o domínio próprio estiver ativo, atualize no `index.html`:

- `og:url`
- `og:image` e `og:image:secure_url`
- `twitter:image`
- `image` do bloco JSON-LD

Atualize também `sitemap.xml` e `robots.txt` se o domínio final mudar.

## WhatsApp

Número de contato: `+55 41 99595-6961`.

Todos os CTAs usam `https://wa.me/5541995956961` com mensagens pré-preenchidas por origem. Os atributos `data-wa` identificam cada origem para tracking.

Para trocar o número, atualize todos os links `wa.me` e também o `tel:+5541995956961` do rodapé.

## Tracking e LGPD

Google Tag Manager ativo com o container `GTM-WDLNM8LL` (script no `<head>` e `<noscript>` logo após `<body>`).

GA4 e Meta Pixel não foram injetados diretamente na página; devem ser configurados como tags dentro do container do GTM.

O JavaScript já possui um hook pronto:

- dispara o evento customizado `dg:whatsapp-click` com `detail.origem`;
- chama `gtag('event', 'generate_lead', ...)` se `window.gtag` existir (inativo enquanto não houver tag GA4/Google configurada no GTM);
- chama `fbq('track', 'Lead', ...)` se `window.fbq` existir (inativo enquanto o Meta Pixel não for configurado no GTM).

Antes de adicionar os pixels, implemente Consent Mode v2, banner de cookies e política de privacidade para atender a LGPD.

## Validação recomendada

Antes de publicar ou após cada deploy:

- Testar todos os botões de WhatsApp no celular e no desktop.
- Confirmar que não existe mais o número antigo `99585-6961`.
- Rodar Lighthouse mobile e desktop.
- Rodar PageSpeed Insights com a URL de produção.
- Validar o JSON-LD no Rich Results Test.
- Validar Open Graph no Facebook Sharing Debugger e clicar em **Scrape Again** após alterar título, descrição ou imagem.
- Colar a URL no WhatsApp e no Facebook para conferir título, descrição e imagem do preview.
- Se o preview estiver desatualizado por cache, compartilhe a URL com `?v=3` uma vez para forçar uma nova leitura.
- Testar 320 px, 390 px, 768 px, 1024 px e 1440 px.
- Testar navegação por teclado no carrossel de avaliações.
- Conferir no Search Console se `sitemap.xml` foi indexado.

## Observações

- O repositório se chama `dg_daniel_montador_curitiba` e a identidade da página é **Daniel Gilberto / DG Montador**.
- Os arquivos originais `Hero.webp`, `logo.png`, `cozinha.webp`, `painel.webp` e `roupeiro.webp` foram mantidos no repositório como fontes, mas são excluídos do deploy por `.vercelignore`.
- O header usa o SVG inline do logotipo. O PNG original não é carregado na página.
- As imagens servidas em produção estão apenas em `assets/`.
