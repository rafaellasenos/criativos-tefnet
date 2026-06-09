# Design System — TEF.NET

> Calibrado a partir dos posts publicados no Instagram (_assets/referencias/).
> O Felipe Torres e o Banguela devem ler este arquivo integralmente antes de qualquer produção.

---

## Identidade Visual

**Nome da empresa:** TEF.NET
**Segmento:** Meios de pagamento — Transferência Eletrônica de Fundos (TEF)
**Tom visual:** Profissional e moderno. Azul tecnológico dominante, composições limpas, texto direto. Transmite autoridade técnica para um público B2B (software houses, revendedores, gestores).

---

## Paleta de Cores

### Regra 60-30-10

**Cor primária (60%) — fundo e áreas dominantes:**
`#4BBFD6` — Azul ciano médio-claro (cor de fundo dominante em todos os posts)

**Cor secundária (30%) — estrutura, containers, split escuro:**
`#1B3A5C` — Azul petróleo/navy (usado no lado escuro dos splits e gradientes)

**Cor de destaque (10%) — palavras em box, badges, checkmarks:**
`#FFFFFF` — Branco (texto, ícones, logo)

---

### Paleta Completa — extraída dos posts publicados

| Nome | Hex | Uso nos criativos |
|------|-----|-------------------|
| Azul ciano (fundo) | `#4BBFD6` | Background principal — quase todos os posts |
| Azul petróleo | `#1B3A5C` | Split escuro, gradiente base, box de destaque |
| Azul escuro destaque | `#2A4A6B` | Retângulo de highlight em palavras-chave |
| Branco | `#FFFFFF` | Texto sobre fundo azul, logo versão clara |
| Preto/escuro texto | `#1A1A1A` | Texto sobre fundo branco (Post 01) |
| Verde checkmark | `#4CAF50` | Ícone de checkmark em listas (Posts 09, 12) |

**Nota:** NÃO usar laranja `#FF9800` como CTA nos criativos — não aparece em nenhum post publicado. O destaque é feito com bold + box azul escuro ou com ícones de checkmark.

---

## Tipografia

**Fonte única:** Poppins (Google Fonts)
> Carregar pesos: `400,600,700,800`
> `https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700;800&display=swap`

**Roboto NÃO é usada nos criativos** — é a fonte do site institucional apenas.

### Hierarquia Tipográfica

> **Tamanhos PADRÃO (validados em produção — usar em todos os templates).**
> A coluna "Padrão" é o tamanho a aplicar por default. A "Faixa" só serve para ajuste fino
> (headline muito longa que precisa encolher, ou copy muito curto que comporta crescer).
> Nunca produzir abaixo do padrão sem justificativa explícita no spec.

| Nível | **Padrão** | Faixa permitida | Peso | Cor (fundo azul) | Cor (fundo branco) |
|-------|-----------|-----------------|------|-------------------|--------------------|
| Headline principal | **60px** | 56–68px | 700–800 | `#FFFFFF` | `#1A1A1A` |
| Palavras em destaque (bold inline / box) | mesmo da headline | mesmo da headline | 700–800 | `#FFFFFF` | `#1A1A1A` |
| Subheadline / corpo | **29px** | 26–32px | 400–600 | `#FFFFFF` | `#1A1A1A` |
| Pre-headline / Labels / badges | **18px** | 16–18px | 600–700 | `#FFFFFF` | — |
| CTA texto | **18px** | 18–22px | 700 | `#FFFFFF` | — |

**Regra de proporção:** headline ÷ corpo ≥ **1.8x** (com os padrões: 60 ÷ 29 = 2.07x ✓).

### Padrão de destaque inline observado nos posts
Frases com **palavras-chave em bold** dentro de frases com peso normal:
- Ex: "Seu cliente sabe quanto perdeu em **taxas que não precisava pagar?**"
- Ex: "TEF não é só maquininha. **TEF é inteligência no seu caixa.**"
- Alternativa: palavra-chave com **retângulo azul escuro** como background (Post 08: "**TEF por lei**")

---

## Logo

**Arquivo:** `_assets/logo-light.png` (versão branca — usada na maioria dos posts)

**Versões:**
- Branca → usar em todos os fundos azuis (maioria dos posts)
- Preta → usar apenas quando fundo for branco/claro
- Ciano (`Logo_2.png`) → usar quando fundo for branco e quiser cor na marca

### Posicionamento — 3 variações observadas nos posts publicados

| Posição | Posts | Quando usar |
|---------|-------|-------------|
| **Canto superior esquerdo** | 08, 05, 12 | Layouts split com imagem à direita |
| **Centralizado no topo** | 09, 10 | Layouts tipográficos ou com objeto centralizado |
| **Centralizado no rodapé** | 01, 04 | Layouts com imagem centralizada ou grande no meio |

**Regra absoluta:** logo presente em 100% das artes, sem exceção.

---

## Estilos de Fundo — 7 variações identificadas nos posts

### Estilo 1 — Azul com Grain/Noise (mais frequente)
Presente em: Posts 09, 10, 12, 01
```css
background-color: #4BBFD6;
/* Noise via SVG filter */
filter: url(#noise);
/* Ou via pseudo-elemento com opacity */
```
Implementação CSS do noise:
```html
<svg style="position:absolute;width:0;height:0">
  <filter id="noise">
    <feTurbulence type="fractalNoise" baseFrequency="0.65" numOctaves="3" stitchTiles="stitch"/>
    <feColorMatrix type="saturate" values="0"/>
    <feBlend in="SourceGraphic" mode="overlay" result="blend"/>
    <feComposite in="blend" in2="SourceGraphic" operator="in"/>
  </filter>
</svg>
<div style="background:#4BBFD6; filter:url(#noise); ..."></div>
```

### Estilo 2 — Gradiente Azul (topo claro → base escuro)
Presente em: Post 04
```css
background: linear-gradient(180deg, #4BBFD6 0%, #1B3A5C 100%);
```

### Estilo 3 — Split Vertical (azul claro | azul escuro)
Presente em: Post 05
```css
/* Metade esquerda */
background: #4BBFD6; /* + noise */
/* Metade direita */
background: #1B3A5C; /* + imagem sobreposta */
```

### Estilo 4 — Split com Foto (azul claro | fotografia/produto)
Presente em: Posts 08, 12, 05
- Fundo azul à esquerda (60%) com texto
- Imagem real do produto/terminal à direita (40-50%), sem container — flutua ou ocupa a coluna inteira
- Linha vertical sutil separando as zonas (opcional)

### Estilo 5 — Curva Orgânica (azul ciano → azul petróleo em forma curva)
Presente em: Post 11
```css
/* Camada SVG com path curvilíneo sobre o fundo primário */
/* A curva sobe da base com a cor secundária */
background: #4BBFD6; /* fundo primário */
/* SVG sobreposto: */
/* <path d="M0,810 L0,400 Q270,160 540,200 Q810,240 1080,80 L1080,810 Z" fill="#1B3A5C"/> */
```
- Fundo primário (ciano) na maior parte
- Forma orgânica do azul petróleo subindo da base em curva ampla
- Logo posicionado na zona de transição entre as duas cores (centralizado)
- Sem grain — textura lisa nas duas áreas

### Estilo 6 — Ângulo em V (azul petróleo topo → ciano base)
Presente em: Post 13
```css
/* SVG com forma triangular/angular */
/* Azul petróleo ocupa topo em forma de ângulo com vértice centralizado na metade do frame */
/* background: #4BBFD6 na base; forma escura em cima via clip-path ou SVG */
clip-path: polygon(0 0, 100% 0, 100% 45%, 50% 60%, 0 45%);
background: #1B3A5C; /* camada de cima */
```
- Azul ciano na base (60% inferior)
- Azul petróleo no topo em forma de ângulo com vértice central apontando para baixo
- Logo centralizado dentro da zona escura, próximo ao vértice
- Composição minimalista — funciona como fundo puro sem texto obrigatório no topo

### Estilo 7 — Split Diagonal (azul ciano | azul petróleo com corte em ângulo)
Presente em: Post 12
```css
/* Variação do split vertical, mas com borda diagonal em vez de linha reta */
/* Lado esquerdo ciano, lado direito petróleo, divisória em ângulo ~15° */
.split-diagonal-left {
  background: #4BBFD6;
  clip-path: polygon(0 0, 58% 0, 48% 100%, 0 100%);
}
.split-diagonal-right {
  background: #1B3A5C;
  clip-path: polygon(58% 0, 100% 0, 100% 100%, 48% 100%);
}
```
- Divisória inclinada (~10-15°) entre azul ciano e azul petróleo
- Ambas as metades têm textura grain
- Watermark do WiFi visível na metade ciano (canto inferior esquerdo)

---

## Card Flutuante — Elemento de Destaque Central

Presente em: Post 10
```css
.card-flutuante {
  background: #FFFFFF;
  border-radius: 32px;
  box-shadow: 0 24px 80px rgba(0, 0, 0, 0.18);
  padding: 80px;
  width: 820px; /* ~76% da largura do frame */
}
```
- Card branco com bordas muito arredondadas (32px+) flutuando sobre o fundo azul
- Sombra profunda para dar sensação de elevação
- Conteúdo (texto, imagem do produto ou mockup) fica dentro do card
- Fundo atrás do card permanece azul ciano com watermark decorativo
- Logo fora do card, no rodapé centralizado

---

## Elemento Decorativo — Watermark do WiFi

Presente nos fundos azuis (Posts 10, 05): o símbolo do WiFi do logo aparece em grande escala, semi-transparente, como elemento decorativo de fundo.

```css
/* Watermark do símbolo WiFi em fundo */
.wifi-watermark {
  position: absolute;
  opacity: 0.08;
  font-size: 600px; /* ou usar o SVG do logo */
  color: #FFFFFF;
  right: -80px;
  top: -80px;
  pointer-events: none;
}
```

---

## Linha Divisória Horizontal

Presente em Posts 05 e 12 — separa headline do subheadline/corpo.
```css
.divider {
  width: 60px;
  height: 2px;
  background: #FFFFFF;
  margin: 20px 0;
  opacity: 0.6;
}
```

---

## Checkmark / Bullet com Ícone

Presente em Posts 09 e 12:
```html
<div class="check-item">
  <span class="check-icon">✓</span>
  <span><strong>Texto em bold</strong> e texto normal</span>
</div>
```
```css
.check-icon {
  background: #2A4A6B;
  color: #FFFFFF;
  border-radius: 50%;
  width: 28px; height: 28px;
  display: flex; align-items: center; justify-content: center;
  font-size: 14px; font-weight: 700;
  flex-shrink: 0;
}
```

---

## CTA — Padrão real observado nos posts

**Atenção:** Os posts publicados NÃO usam botão sólido com cor de fundo. O CTA é texto com destaque.

| Estilo CTA | Exemplo | Posts |
|-----------|---------|-------|
| Texto bold + instrução | "**Leia a legenda!** Entender essa diferença pode mudar o jogo." | 05 |
| Label uppercase + ícone chevron | "LEIA A LEGENDA ↓" | 10 |
| Sem CTA explícito | — | 01, 04, 08, 09, 12 |

```css
/* CTA estilo "leia a legenda" */
.cta-text {
  font-family: 'Poppins', sans-serif;
  font-size: 20px;
  color: #FFFFFF;
  letter-spacing: 2px;
  text-transform: uppercase;
  font-weight: 700;
}
.cta-chevron {
  /* ícone de seta para baixo abaixo do texto */
  border: 2px solid rgba(255,255,255,0.6);
  border-radius: 50%;
  width: 36px; height: 36px;
}
```

---

## Elementos 3D e Objetos de Produto

Alguns posts usam renderizações 3D ou fotos de produto como elemento visual central:
- **3D isolado** (Post 01: triângulo de atenção, Post 09: escudo): objeto flutuando sobre o fundo, sem moldura
- **Foto de produto real** (Posts 08, 05, 12: terminais TEF, smartphone): foto tratada, integrada ao layout split
- **Foto de conceito** (Post 04: maço de notas): imagem centralizada sobre gradiente

Para produtos TEF: buscar imagens de **terminais de pagamento**, **smartphones com app de pagamento**, **interfaces de sistema de caixa**.

---

## Área Segura

Margem mínima de **80px** em todos os lados para elementos de texto.
Logo deve ter ao menos **108px** de distância da borda.

---

## Border Radius

| Uso | Valor |
|-----|-------|
| Checkmark icon | 50% (círculo) |
| Badge / label | 4px |
| Cards internos | 12px |
| Botão CTA (se usar) | 6px |

---

## Referências disponíveis em `_assets/referencias/`

| Arquivo | Layout | Fundo | Logo | Objeto |
|---------|--------|-------|------|--------|
| Post 01.png | Split — objeto direita, texto esquerda | Azul ciano + noise | Rodapé centralizado | 3D triângulo atenção |
| Post 04.png | Objeto centralizado, texto topo e base | Gradiente azul → petróleo | Rodapé centralizado | Maço de notas R$100 |
| Post 05.jpeg | Split vertical — azul claro / azul escuro + imagem | Split azul claro + escuro | Esquerda topo | Terminal TEF + brain holográfico |
| Post 08.png | Split — texto esquerda, terminal direita | Azul ciano + watermark mapa | Esquerda topo | Terminal TEF real |
| Post 09.png | Objeto centralizado + badges | Azul ciano + noise | Topo centralizado | Escudo 3D azul |
| Post 10.png | Tipográfico puro | Azul ciano + noise + WiFi watermark | Topo centralizado | — |
| Post 12.png | Split — texto esquerda, smartphone direita | Azul ciano + noise | Esquerda topo | Mão segurando smartphone |
| Post 10-card.png | Card branco flutuante centralizado | Azul ciano + watermark WiFi diagonal | Rodapé centralizado (versão colorida) | Card branco vazio (zona de conteúdo) |
| Post 11-curva.png | Curva orgânica — fundo bicolor | Azul ciano + curva petróleo subindo da base | Centralizado na zona de transição | — |
| Post 12-split-diagonal.png | Split diagonal — ciano / petróleo | Split com borda inclinada + grain | Ausente no corte visível | — |
| Post 13-angulo-v.png | Ângulo em V — petróleo topo / ciano base | Petróleo em forma angular + ciano na base | Centralizado dentro da zona escura | — |
| Post 14-card-foto.png | Card branco sobre foto de terminal com overlay azul | Foto real + overlay azul + card branco centralizado | Dentro do card | Terminal TEF |
| PNG-01-card-wifi.png | PNG transparente — card + WiFi ciano | 3 camadas: foto (z0) + PNG overlay (z1) + texto (z2). Card branco revela a foto | — | Foto escolhida pelo Thiago |
| PNG-02-angulo-petroleo.png | PNG transparente — ângulo V petróleo na base | 3 camadas: foto (z0) + PNG overlay (z1) + texto (z2). Área petróleo sólida na base | — | Foto escolhida pelo Thiago |
| PNG-03-split-petroleo.png | PNG transparente — split vertical petróleo/branco+WiFi | 3 camadas: foto (z0) + PNG overlay (z1) + texto (z2). Lado esquerdo petróleo sólido (texto), lado direito revela a foto | — | Foto escolhida pelo Thiago |
| PNG-04-fundo-petroleo.png | PNG transparente — fundo petróleo liso texturizado | Fundo petróleo sólido com textura grain. Cobre toda a imagem. Texto em branco centralizado | — | — (PNG sólido, sem área transparente) |
