# Squad Memory — Criativos Estáticos TEF.NET

> Mantido pelo Alfandega. Atualizado após cada arte aprovada.

---

## Padrões Visuais Validados — fonte: 7 posts publicados no Instagram

### Cor dominante
- Azul ciano médio-claro `#4BBFD6` é o fundo de praticamente todos os posts
- Azul petróleo `#1B3A5C` aparece no lado escuro dos splits e nos gradientes
- Branco `#FFFFFF` é a cor do texto e do logo na maioria das artes

### Tipografia
- **Fonte:** Poppins — única família usada nos criativos
- Destaque inline: mistura de peso 400 no texto corrido com 700–800 nas palavras-chave, na mesma frase
- Alternativa de destaque: retângulo azul escuro `#2A4A6B` como background de palavra-chave

### Fundo — padrão mais frequente
- Azul ciano `#4BBFD6` **com noise/grain** — presente em 5 dos 7 posts (01, 09, 10, 12, parte do 05)
- Gradiente azul claro → petróleo (Post 04)
- Split vertical azul claro / azul escuro com imagem (Post 05)

### Logo
- 100% de presença — nenhum post sem logo
- Layouts split: logo canto superior esquerdo
- Layouts tipográficos ou objeto centralizado: logo topo centralizado
- Layouts com grande objeto central: logo rodapé centralizado

### CTA
- **Não há botão sólido** nos posts publicados
- CTA é textual: "Leia a legenda" em uppercase com chevron, ou texto em bold inline
- Vários posts não têm CTA algum

### Elementos recorrentes
- Linha divisória horizontal branca (espessura ~2px, largura ~60px) entre headline e corpo
- Ícones de checkmark azul escuro circulares em listas de benefícios
- Watermark do símbolo WiFi semi-transparente no fundo (opacity ~0.08)
- Objetos 3D ou fotos de produto integrados à composição (sem moldura/card)

### Objetos/imagens nos posts
- Terminais TEF reais (pinpad, smartphone com app)
- Renders 3D isolados (escudo, triângulo de atenção)
- Fotos conceituais (maço de notas, mão segurando dispositivo)
- Pexels: buscar por "payment terminal", "pos machine", "fintech", "money", "business payment"

---

## Regras de Diversidade Visual

- Não repetir o mesmo estilo de fundo em 2 artes seguidas
- Alternar posição do logo entre runs (esquerda topo → centralizado topo → rodapé)
- Máximo 2 artes seguidas com layout split — intercalar com tipográfico ou objeto centralizado
- Cooldown de 14 dias para reutilizar o mesmo template

---

## Histórico de Artes Produzidas

> Vazio — instalação limpa. O Alfandega registra aqui cada arte aprovada.

| Run | Data | Layout | Fundo | Logo | Template | Aprovado? |
|-----|------|--------|-------|------|----------|-----------|
| — | — | — | — | — | — | — |

---

## Notas do Alfandega

- (registrar aqui aprendizados de reprovações e padrões que funcionam bem)

## Calibração de Qualidade do PNG (2026-06-08)

Padrões elevados aplicados em todo o pipeline:
- **Export:** `deviceScaleFactor: 3` → PNG 3240×4050px (era scale 2). Espera de fonte = `await document.fonts.ready` + 300ms. PNG otimizado lossless (oxipng/pngquant).
- **Imagem (Thiago):** sempre baixar `src.original`/`large2x` do Pexels; mínimo 1500px no menor lado (2400px se fullbleed).
- **Design (Felipe):** razão headline/corpo ≥ 1.8x; pesos distintos (700-800 vs 400-600); contraste ≥ 4.5:1; palavra-chave sempre destacada; headline > 40 chars → quebra explícita.
- **Avaliação (Alfandega):** avaliar o PIXEL via visão, não o spec. Checar resolução (3240×4050), nitidez/fonte fallback, área segura (108px). Imagem pixelada → erro Thiago.

## Tamanhos de Fonte PADRÃO (2026-06-08 — definido pelo usuário)

Validados em produção e fixados como default para TODOS os templates:
- **Headline:** 60px / 800 (faixa 56–68px)
- **Subheadline / corpo:** 29px / 400 (faixa 26–32px)
- **Pre-headline / labels / CTA:** 18px / 600–700
- Proporção headline÷corpo = 2.07x (≥1.8x exigido)
Fonte da verdade: tabela "Hierarquia Tipográfica" em design-system.md. Só sair do padrão com justificativa explícita no spec.

## Seleção de Imagens — anti-repetição (2026-06-08)

Problema: Thiago trazia sempre as mesmas fotos (per_page=5, pegava a #1, sem histórico).
Solução em 3 camadas:
1. **Histórico** `_assets/_usadas.yaml` — cooldown de 45 dias por pexels_id; não repetir o mesmo query em 3 runs.
2. **Busca ampla** — per_page=15 + página aleatória (1-3) + orientation; escolher de shortlist de 3, nunca a #1 automática.
3. **Termos âncora+contexto** — toda busca tem âncora de PAGAMENTO (card payment, pos machine, pinpad, contactless...) + contexto variável (varejo, restaurante, posto, farmácia, cafe...). Regra do usuário: **tema SEMPRE meios de pagamento**, só o contexto varia.
Detalhe: algumas fotos (ex: pexels 5239817) rankeiam alto em vários termos — por isso o histórico é essencial além da variação de busca.
