# Criativos Estáticos — Feed Instagram (TEF.NET)

Squad de produção de artes estáticas profissionais para feed do Instagram (1080×1350px).
Cole sua copy → a squad seleciona/gera a imagem, aplica o design system da marca, constrói em
HTML/CSS e exporta PNG em alta resolução via Puppeteer.

## Pipeline

1. **Ministro da Informação** — valida pré-requisitos (chaves de API, logo, design system)
2. **Thiago Rocha** — define a imagem: banco de fotos (Pexels), **geração por IA (FLUX)** ou tipográfico
3. **Felipe Torres** — monta o Batch Spec (template, cores 60-30-10, tipografia)
4. **Banguela** — constrói em HTML/CSS e exporta o PNG via Puppeteer
5. **Alfândega** — avalia 9 critérios visuais e aprova ou devolve para correção

## Instalação do zero (outra máquina)

1. **Clone** este repositório.
2. **Configure as chaves de API.** Copie `.env.example` para `.env` e preencha:
   ```
   PEXELS_API_KEY=...      # gratuito em pexels.com/api  (opcional)
   HF_API_TOKEN=hf_...     # gratuito em huggingface.co/settings/tokens (opcional, p/ geração por IA)
   ```
   Ambas são opcionais — sem elas a squad usa templates tipográficos puros. O Ministro da
   Informação valida e orienta no início.
3. **Coloque o logo** em `_assets/logo-light.png` (versão clara, para fundos escuros).
4. **Revise o `design-system.md`** com a identidade da marca (cores, fonte, regras de logo).
5. **Node.js** é necessário — o Banguela instala o Puppeteer automaticamente na primeira execução.
   > Nota: se a squad estiver numa pasta de drive sincronizado (Google Drive/OneDrive), instale o
   > Puppeteer em disco local — a extração do npm pode corromper arquivos no drive virtual.

## Gerar uma arte

Abra o Claude Code nesta pasta e cole:

```
Gerar arte estática para o feed.

Headline: [sua headline]
Subheadline: [seu subheadline]
CTA: [seu CTA — ou "sem CTA"]
```

A arte fica em `outputs/Social Media/[Mês_Ano]/`.

## Estrutura

```
criativos-estaticos/
├── squad.yaml              configuração da squad e pipeline
├── design-system.md        identidade visual da marca
├── COMO-USAR.md            guia detalhado
├── .env.example            modelo de chaves de API (copie para .env)
├── agents/                 os 6 agentes da squad
├── templates/              biblioteca de layouts (base t01–t16 + personalizados TEF t17–t25)
├── _assets/
│   ├── logo-light.png      logo da marca
│   ├── equipamentos-tef.md referência visual das máquinas TEF (para geração por IA)
│   ├── referencias/        posts publicados + overlays PNG (referência de identidade)
│   └── _usadas.yaml        controle anti-repetição de imagens
├── _memory/                aprendizados visuais validados (mantido pelo Alfândega)
└── outputs/                artes geradas (não versionadas)
```

> Documentação completa em [`COMO-USAR.md`](COMO-USAR.md).
