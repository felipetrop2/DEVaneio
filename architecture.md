# Arquitetura — DEVaneio

## Stack
Site estático puro (sem framework/build): `index.html` + `css/style.css` + `js/main.js`. Publicação estática: arquivos em `public/` (`build.command: "true"`, `outputDirectory: "public"`), `public/manus-routes.json`. Dev: `python3 -m http.server 3000 --directory public`.

## Estrutura
- `public/index.html` — página única com seções âncora (#inicio, #templates, #servicos, #planos, #sobre, #pos-venda, #contato). Ícones SVG inline via `<symbol>`/`<use>`.
- `public/css/style.css` — tokens de design em `:root`, seções por bloco, media queries 1080/980/640/420px, tema alto contraste (`body.high-contrast`).
- `public/js/main.js` — gera cards de templates, monta links wa.me com `data-wa`, menu mobile, link ativo (scroll spy), reveal ao rolar, botão flutuante de WhatsApp, acessibilidade (escala de fonte e contraste em localStorage).
- `public/img/` — `logo-sm.png` (logo transparente 900px), `icon.png` (favicon), `mark.png` / `mark-sm.png` (símbolo `</>` extraído da logo, usado no visual do hero), `covers/<segmento>/capa.webp` (capas dos templates).
- `assets/images/` — logo/ícone para branding do projeto (`app.config.ts`).

## Design
- **Movimento**: Tech neon futurista — glassmorphism escuro com bordas em gradiente luminoso.
- **Princípios**: contraste alto sobre navy profundo; gradientes como assinatura, nunca como fundo inteiro; cartas com borda-gradiente de 2px; micro-interações discretas.
- **Cor**: navy profundo (#05041a, #020316) representa tecnologia; ciano (#00d4ff) = energia/ação; violeta (#8b2bff) = criatividade; gradiente ciano→azul→violeta replica a marca.
- **Layout**: hero em duas colunas com o símbolo `</>` em órbita (anéis animados, halo neon e partículas) e três badges flutuantes; marquee; grids assimétricos (stats deslocados, combos com preenchimento diferenciado).
- **Elementos-assinatura**: borda-gradiente 2px, kicker com traço gradiente, glow neon em preços e botões.
- **Interação**: hover eleva e intensifica o glow; botão WhatsApp expande opções de número.
- **Animação**: reveal por IntersectionObserver, float do banner no hero, pulse no botão de WhatsApp; respeita `prefers-reduced-motion`.
- **Tipografia**: Space Grotesk (títulos, geométrica tech, ecoa o logo) + Plus Jakarta Sans (texto).
- **Essência**: agência digital acessível para pequenos negócios brasileiros — rápida, direta, confiável. Adjetivos: tecnológica, ágil, confiável.
- **Voz**: direta e orientada a resultado. Ex.: "Ponha seu negócio online com tecnologia que vende." / "Preço fechado, sem surpresas de mensalidade."
- **Logo**: fornecido pelo usuário (logo neon com símbolo `</>` em elipse orbital).
- **Cor assinatura**: Ciano neon #00d4ff.
