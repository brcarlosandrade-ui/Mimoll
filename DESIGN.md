---
name: Mimoll
description: Loja de bairro vibrante e especial — onde compras do dia a dia viram pequenas celebrações.
colors:
  sun-yellow: "#FFD600"
  coral: "#FF4040"
  coral-deep: "#E03030"
  navy: "#0F1B4D"
  navy-deep: "#08102E"
  blue-stationery: "#2D5BE3"
  pink-toys: "#FF3B85"
  teal-tech: "#00B896"
  amber-school: "#FF8C00"
  purple-art: "#9B59B6"
  ink: "#1A1235"
  muted: "#6B6784"
  cream: "#FFF8EE"
  white: "#FFFFFF"
typography:
  display:
    fontFamily: "Dela Gothic One, sans-serif"
    fontSize: "clamp(3rem, 6.5vw, 5.5rem)"
    fontWeight: 400
    lineHeight: 1.02
    letterSpacing: "-0.015em"
  headline:
    fontFamily: "Nunito, sans-serif"
    fontSize: "clamp(1.8rem, 4vw, 2.5rem)"
    fontWeight: 900
    lineHeight: 1.15
  title:
    fontFamily: "Nunito, sans-serif"
    fontSize: "1.05rem"
    fontWeight: 800
    lineHeight: 1.4
  body:
    fontFamily: "Inter, sans-serif"
    fontSize: "0.95rem"
    fontWeight: 400
    lineHeight: 1.7
  label:
    fontFamily: "Nunito, sans-serif"
    fontSize: "0.72rem"
    fontWeight: 900
    letterSpacing: "0.15em"
rounded:
  pill: "100px"
  xl: "20px"
  lg: "10px"
  sm: "50%"
spacing:
  xs: "8px"
  sm: "16px"
  md: "24px"
  lg: "32px"
  xl: "48px"
  section: "96px"
components:
  button-primary:
    backgroundColor: "{colors.coral}"
    textColor: "{colors.white}"
    rounded: "{rounded.pill}"
    padding: "0.65rem 1.4rem"
  button-primary-hover:
    backgroundColor: "{colors.coral-deep}"
  button-navy:
    backgroundColor: "{colors.navy}"
    textColor: "{colors.sun-yellow}"
    rounded: "{rounded.pill}"
    padding: "0.65rem 1.4rem"
  button-outline:
    backgroundColor: "transparent"
    textColor: "{colors.navy}"
    rounded: "{rounded.pill}"
    padding: "0.65rem 1.4rem"
  card:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: "1.6rem 1.75rem 1.75rem"
  nav-link:
    textColor: "{colors.muted}"
    typography: "{typography.body}"
  nav-link-hover:
    textColor: "{colors.navy}"
---

# Design System: Mimoll

## 1. Overview

**Creative North Star: "O Canto Mágico do Bairro"**

A Mimoll é uma loja física no Bacacheri, Curitiba, com mais de 4.800 avaliações e nota 4,8 no Google. O sistema visual traduz essa reputação em código: calor real, personalidade genuína, cor usada com intenção. Cada elemento do design deve fazer o usuário sentir que a Mimoll é especial — não apenas uma loja de bairro qualquer, mas aquela que todo mundo conhece e recomenda.

A paleta é vibrante e coerente. O amarelo-sol é o território da marca — brilhante, reconhecível, feliz como uma caixa de lápis de cor nova. O azul-marinho ancora a confiança e dá peso. O coral convida para a ação. As cinco cores de categoria (azul-papelaria, rosa-brinquedos, verde-informática, âmbar-escolar, roxo-arte) diferenciam os departamentos sem fragmentar a identidade: cada uma tem seu espaço, e fica nele.

Este sistema rejeita explicitamente: bazar genérico de cores sem harmonia, e-commerce frio e corporativo sem calor humano, e estética dark/tech de startups que não tem nada a ver com papelaria e brinquedos.

**Key Characteristics:**
- Amarelo-sol como território de marca inconfundível
- Tipografia bold e expressiva (Dela Gothic One + Nunito) — a loja tem voz
- Cards arredondados (20px), botões pilula (100px) — sem arestas, como o atendimento
- Sombras coloridas suaves combinadas com a categoria — hover que encanta
- Personalidade de bairro: próxima, confiável, memorável

## 2. Colors: A Paleta do Canto Mágico

O sistema parte de dois âncoras (amarelo-sol e azul-marinho) e expande com coral para ação e cinco cores de categoria para departamentos. Neutros quentes (cream, white) e frios (ink, muted) completam sem disputar atenção.

### Primary
- **Amarelo Sol** (`#FFD600`): O território da marca. Fundo do hero, números dos stats, logo no footer. Sua saturação máxima é intencional — quando aparece, é a Mimoll falando alto.
- **Coral Vivo** (`#FF4040`): A cor da ação. Botões CTA principais, badge de WhatsApp, links de urgência. Hover escurece para Coral Fundo (`#E03030`).

### Secondary
- **Azul Marinho** (`#0F1B4D`): A base de confiança. Header, stats bar, footer, CTAs secundários. Texto amarelo-sol sobre ele — o par de maior contraste do sistema.
- **Azul Noite** (`#08102E`): A versão mais profunda do marinho. Apenas para o rodapé mais escuro e superfícies de maior inset.

### Tertiary (Categorias — cada uma tem seu espaço, e fica nele)
- **Azul Papelaria** (`#2D5BE3`): Seção de papelaria — band, ícone, ghost link.
- **Rosa Brinquedos** (`#FF3B85`): Seção de brinquedos.
- **Verde Informática** (`#00B896`): Seção de informática.
- **Âmbar Escolar** (`#FF8C00`): Material escolar.
- **Roxo Arte** (`#9B59B6`): Arte e decoração.

### Neutral
- **Tinta de Bairro** (`#1A1235`): Texto do corpo e títulos de cards em fundos claros. Azul-tintado, nunca preto puro.
- **Cinza Mapeado** (`#6B6784`): Texto secundário, descrições de cards, captions. Nunca em texto crítico.
- **Creme** (`#FFF8EE`): Fundo da seção Sobre. Uma única variação quente — não é o fundo padrão.
- **Branco** (`#FFFFFF`): Fundo de cards, página base, elementos sobre marinho.

**The Amarelo Como Território Rule.** O amarelo-sol é o âncora da marca. Fora do hero, ele aparece em momentos-chave: logo no footer, números de stats, highlight de badges. Sua raridade fora do hero é deliberada — deve sempre sentir como uma recompensa visual, não como wallpaper.

**The Categoria Fica em Casa Rule.** Cada cor de categoria tem exatamente dois usos: a band de 5px no topo do card e o ghost link dentro daquele card. Elas não migram para outros contextos — nenhuma seção fora da grade de serviços usa as cores de categoria.

## 3. Typography: Duas Vozes, Uma Identidade

**Display Font:** Dela Gothic One (sem-serif de peso único, impacto máximo)
**Body/UI Font:** Nunito (sans-serif arredondado, funciona em 9 pesos)
**Labels/Meta Font:** Inter (sans-serif neutro de precisão para endereços, horários, meta)

**Character:** Duas vozes que nunca competem. Dela Gothic One chega com presença e não precisa de variação de peso — ela já é o peso. Nunito é o motor warm e versátil: em weight 900 nos títulos de seção, em weight 800 nos CTAs, em weight 400 nas descrições. Inter aparece apenas onde a neutralidade é virtude — endereço, horário, meta-informação.

### Hierarquia

- **Display · h1** (weight 400, clamp(3rem, 6.5vw, 5.5rem), lh 1.02): O título herói de três palavras. Apenas no hero — uma instância por página.
- **Headline · h2** (Nunito weight 900, clamp(1.8rem, 4vw, 2.5rem), lh 1.15): Títulos de seção. Âncoras visuais entre os blocos.
- **Title · h3** (Nunito weight 800, 1.05rem, lh 1.4): Títulos de cards e painéis de contato.
- **Body** (Inter weight 400-500, 0.875–0.95rem, lh 1.65–1.75): Descrições de cards, corpo do texto. Limite de 65-75ch.
- **Label** (Nunito weight 900, 0.72rem, uppercase, ls 0.15em): Eyebrows de seção. Usar com moderação — não em toda seção.

**The Single-Weight Display Rule.** Dela Gothic One vem em um único peso. Use-o apenas em escala de display (h1, grandes números de stats). Abaixo de 1.8rem, perde caráter e lê como novidade em vez de declaração.

**The Bold Body Exception Rule.** Nunito em weight 800-900 é permitido apenas para labels de botão e títulos de cards. Em corpo de texto corrido (≥2 frases), peso máximo é 500. Texto de leitura não grita.

## 4. Elevation

O sistema Mimoll usa sombras difusas coloridas para estados de hover, reservando sombra de offset duro exclusivamente para o frame do hero. Cards repousam planos e sobem suavemente ao serem tocados — o glow sempre combina com o accent da categoria do card.

### Vocabulário de Sombra

- **Frame Hero** (`14px 14px 0 #0F1B4D`): Offset duro, gráfico, como objeto físico pinado num quadro. A exceção do sistema — estrutural, não decorativa.
- **Card Hover — categoria** (`0 18px 44px rgba(R,G,B,0.16)`): Difusa, suave, sempre na cor da categoria. Ex.: azul-papelaria → `rgba(45,91,227,0.16)`.
- **Botão CTA hover** (`0 8px 24px rgba(255,64,64,0.35)` para coral / `0 8px 24px rgba(15,27,77,0.30)` para marinho): Lift colorido sinaliza pronto pra clicar.
- **WhatsApp float** (`0 4px 22px rgba(37,211,102,0.45)`): Glow verde — consistente com a plataforma.

**The Glow Matches the Category Rule.** Sombras de hover em cards são sempre na cor da categoria daquele card, a 16% de opacidade. Jamais usar uma sombra neutra genérica em card de categoria.

**The One Structural Shadow Rule.** Sombra de offset duro (`N px N px 0`) é reservada para o frame do hero. Todo o resto do sistema usa sombras ambient e difusas.

## 5. Components

### Buttons

Redondos e convidativos — pilula (100px) por filosofia, não por default. Aqui, arestas em botões não fazem sentido.

- **CTA Principal (coral):** Fill coral, texto branco, font Nunito 800 0.9rem, padding 0.65rem 1.4rem. Hover: fill coral-deep + `translateY(-2px)` + glow `0 8px 24px rgba(255,64,64,0.35)`.
- **CTA Secundário (marinho):** Fill marinho, texto amarelo-sol. Hover: marinho mais claro + glow marinho.
- **Outline:** Transparent, borda 2px marinho, texto marinho. Hover: fill marinho, texto vira amarelo-sol.
- **Ghost:** Texto na cor da categoria + seta `→`. Hover: gap aumenta de 0.35rem para 0.65rem via transition.

### Cards de Serviço

Branco, border-radius 20px, borda leve `rgba(15,27,77,0.07)`. Band de 5px no topo na cor da categoria (o único lugar onde as cores de categoria aparecem nos cards). Planos ao descanso, sobem 6px + glow de categoria no hover.

Estrutura interna fixa: band → card-body → ícone (44px, radius 10px, bg tintado da categoria) → título (Nunito 800) → descrição (Inter 400) → ghost link.

Sem cards aninhados. Sem variações de tamanho na grid. A grade é o sistema — os cards são suas células.

### Hero Photo Frame

Border-radius 22px, borda 5px marinho (`#0F1B4D`), sombra de offset `14px 14px 0 #0F1B4D`. Leve rotação de 1.5deg dá fisicalidade — como uma foto tirada da prateleira e colocada na vitrine. Hover: rotação vai a 0 + scale(1.02), transição 0.35s ease.

### Navegação

Header fixo (64px), branco a 97% de opacidade + backdrop-filter blur 12px. Logo: Dela Gothic One, azul-marinho. Nav links: Inter 500 0.875rem, cinza-mapeado ao descanso, marinho no hover. CTA: botão coral pilula. Scroll acima de 20px: box-shadow suave aparece.

Mobile: hamburger (3 linhas, 24px) → menu full-width branco com links em Inter e botão coral centralizado.

### Stats Bar

Fundo marinho (#0F1B4D), números em Dela Gothic One (2rem) na cor amarelo-sol, labels em Inter 0.72rem branco a 50%. Divisores verticais a 12% de branco. A única seção onde o marinho é o chão e o amarelo flutua sobre ele.

### FAQ (Accordion)

Borda inferior em marinho 7% de opacidade. Summary em Nunito 700 1.05rem marinho, cursor pointer, com botão circular amarelo (28px, 50%) + sinal `+`. Aberto: botão roda 45deg. Corpo: Inter 0.95rem cinza-mapeado, lh 1.75.

## 6. Do's and Don'ts

### Do

- **Use amarelo-sol (`#FFD600`) no hero** — é a identidade visual mais forte da Mimoll. Não esconda atrás de gradientes ou overlays.
- **Arredonde tudo que é interativo** — pilula (100px) para botões, 20px para cards, 10px para ícones de card. A Mimoll não tem arestas.
- **Combine a cor do glow de hover com a categoria do card** — azul para papelaria, rosa para brinquedos, etc. Nunca um glow neutro.
- **Use Nunito em weight 800+ para CTAs e títulos de card** — a voz da Mimoll é direta e bold, nunca tímida.
- **Mantenha cores de categoria dentro das suas seções** — band de card e ghost link, e só isso.
- **Escreva como uma pessoa do bairro** — próxima, sem formalidade excessiva, sem jargão de e-commerce.

### Don't

- **Não use dark mode, estética tech/startup, neon, ou gradientes de app** — são anti-references explícitos. A Mimoll é uma loja de papelaria e brinquedos, não uma fintech.
- **Não use glassmorphism ou blur decorativo** — o sistema não tem superfícies de vidro.
- **Não crie layouts de e-commerce** (grade de produtos, carrinho, checkout) — a venda acontece na loja física e pelo WhatsApp.
- **Não use Dela Gothic One abaixo de 1.8rem** — perde identidade e vira curiosidade ao invés de declaração.
- **Não use gradiente de texto** (`background-clip: text`) — a cor da Mimoll é sempre sólida e direta.
- **Não use stripe de borda colorida** (`border-left/right > 1px`) em cards — use a band de 5px no topo ou background tintado.
- **Não multiplique os eyebrows** (label uppercase em cada seção) — reserve para no máximo 2 seções onde a hierarquia precisa de âncora.
- **Não invente sombras genéricas neutras** — todas as sombras têm cor intencional. Uma caixa-shadow cinza anônima não existe neste sistema.
