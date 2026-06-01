# Design System — Diário de Viagem Tech Elite

> Estética: **diário de viagem / caderno de bordo editorial**. Papel de mapa
> envelhecido com textura de grão, tinta azul-marinho, acento de **carimbo
> vermelho** e detalhes táteis (fita adesiva, cartões inclinados como postais,
> carimbos de passaporte, bilhetes recortados). O oposto de um visual corporativo
> limpo — é caloroso, nostálgico e cheio de personalidade de quem coleciona
> lembranças de viagem. Fonte da verdade: `execution/static/index.html`.

## Overview

A interface é um painel ao vivo do harness de viagens. A página abre com um **hero** em
papel de mapa: manchete enorme em DM Serif Display (serifada com personalidade) com uma
palavra em itálico vermelho-carimbo, e ao lado uma **ficha de embarque** que parece um
cartão de viagem real — levemente torto, com um pedaço de **fita adesiva** ("washi tape")
colado no topo. Abaixo, o **pipeline** das 14 etapas aparece como cards numerados que
acendem um a um (estado "em pesquisa" com brilho azul pulsante → "carimbado" com selo ✓).
Na lateral direita, os resultados de cada agente se acumulam e, ao final, surge o **guia da
viagem** estilo caderno de bordo — borda dupla, fita, leve rotação, marcadores em latão.

**Características de assinatura:**

- Papel de mapa (`#F3E9D2`) com **grão de papel** (SVG noise, opacidade ~4,5%) sobre tudo
- Acento **vermelho-carimbo** (`#C0392B`) como cor de assinatura; **azul-petróleo** (`#1F6F78`) como secundária (mar, água); **latão/mostarda** (`#C68B2C`) como detalhe; **azul-marinho** (`#16242E`) nas faixas escuras
- Tipografia editorial: **DM Serif Display** (display, com itálicos), **Spectral** (corpo, com itálicos), **Courier Prime** (mono/etiquetas — clima de bilhete e carimbo)
- Detalhes táteis: efeito de **fita adesiva** (`::before`), **cartões inclinados** (`rotate(-1deg)` como postais), **carimbo de passaporte** para o badge de modo, **régua tracejada** estilo "recorte aqui" / rota no mapa
- Números de etapa grandes e serifados; marcadores de lista em bolinha de latão; passos em algarismos itálicos vermelhos
- **Transparência da LLM**: cada etapa exibe o modelo que a executa (chip "motor")
- O guia final abre em **modal** rico (não inline), agregando todo o contexto do pipeline

## Colors

Definidos como CSS variables em `:root`.

### Papel & superfícies
- **Paper** (`#F3E9D2`): fundo de mapa envelhecido, areia clara e quente
- **Paper-2** (`#EAD9B8`): superfície mais profunda (inputs, badges, progresso, "em pesquisa")
- **Card** (`#FBF5E6`): cartões claros (ficha, etapas, painel, guia)

### Tinta (texto)
- **Ink** (`#16242E`): azul-marinho de tinta de caneta, texto principal e manchetes
- **Ink-soft** (`#4C5C61`): azul-acinzentado suave, corpo secundário e legendas
- **Ink-faint** (`#9CA59B`): tom claro, placeholders, números de etapa em repouso

### Acentos
- **Stamp** (`#C0392B`): vermelho-carimbo — acento primário (CTA, estado ativo, ênfases)
- **Stamp-deep** (`#962D24`): hover/pressionado e textos sobre tons claros
- **Stamp-soft** (`#F0D6CF`): fundo de selos, anel de foco, segunda linha da borda do cartão
- **Ocean** (`#1F6F78`): azul-petróleo — secundário (água, mar, rotas, links)
- **Brass** (`#C68B2C`): latão/mostarda — detalhe (fita adesiva, marcadores, gradiente, número concluído)
- **Navy** (`#16242E`): azul-marinho profundo — faixa promo e elementos escuros

### Fios (bordas/divisórias)
- **Line** (`#DBC9A4`): fio quente padrão (bordas de cards, régua pontilhada)
- **Line-soft** (`#E6D7B7`): divisórias mais discretas

### Atmosfera de fundo
Sobre a cor `paper`, dois gradientes radiais sutis dão profundidade:
- azul-petróleo no topo-direito: `radial-gradient(1100px 600px at 88% -8%, rgba(31,111,120,.14), transparent 60%)`
- vermelho-carimbo na esquerda: `radial-gradient(800px 500px at -5% 10%, rgba(192,57,43,.07), transparent 55%)`
- **grão**: overlay fixo `feTurbulence fractalNoise baseFrequency=0.85`, opacidade `.045`, `z-index: 9999`, `pointer-events: none`

## Typography

### Famílias (Google Fonts)
- **DM Serif Display** (display): serifada editorial de alto contraste, elegante e characterful. Usa **itálicos** para os destaques. Manchetes, títulos de seção, wordmark, labels, títulos do guia.
- **Spectral** (corpo): serifada de leitura, com vários pesos e itálicos, para texto corrido e subtítulos.
- **Courier Prime** (mono): datilográfica para etiquetas, eyebrows, badges, durações, JSON e o badge de modo. Sempre em UPPERCASE com letter-spacing nas etiquetas — reforça o clima de bilhete/cartão de embarque.

### Hierarquia

| Uso | Família | Tamanho | Peso | Detalhes |
| --- | --- | --- | --- | --- |
| Manchete hero | DM Serif Display | `clamp(40px,6.4vw,82px)` | 400 | line-height .98, ls -1px; `em` itálico vermelho |
| Título de seção | DM Serif Display | 30px | 400 | ls -.4px; `em` itálico vermelho |
| Wordmark | DM Serif Display | 25px | 400 | `em` itálico vermelho |
| Título do guia | DM Serif Display | 24px | 400 | ls -.4px |
| Subtítulo de bloco (h5) | Spectral itálico | 16px | 600 | cor vermelha, borda inferior line-soft |
| Label de form | DM Serif Display itálico | 16px | 400 | — |
| Nome de etapa / result | DM Serif Display / Spectral | 18 / 15.5px | 400/600 | — |
| Corpo | Spectral | 17px | 400 | line-height 1.6 |
| Subtítulo hero | Spectral | `clamp(17px,1.8vw,20px)` | 400 | cor ink-soft |
| Eyebrow / kicker / tag / badge / modo / duração | Courier Prime | 10–13px | 400/700 | UPPERCASE, letter-spacing 1–2.5px |

### Princípios
- Manchetes em DM Serif Display com leading apertado (.98) e letter-spacing negativo.
- Itálico (DM Serif / Spectral) é o gesto de ênfase (palavra-chave, títulos de bloco, labels).
- Toda etiqueta funcional (modo, status, durações, eyebrows) vai em Courier Prime maiúsculo — reforça o clima de "cartão de embarque / carimbo".

## Layout

### Espaçamento & container
- Container central: `max-width: 1200px`, padding lateral `clamp(18px,4vw,46px)`.
- Hero: grid 2 colunas `1.1fr .9fr`, gap `clamp(30px,5vw,70px)`.
- Workspace: grid `1fr 390px` (pipeline + sidebar), gap 36px, `align-items: start`.
- Pipeline: grid de 2 colunas, gap 16px.

### Régua decorativa
Divisória estilo bilhete/rota de mapa: `repeating-linear-gradient(90deg, line 0 8px, transparent 8px 14px)` (pontilhado, como "recorte aqui").

## Elevation & Depth

Sombras quentes (base em `rgba(22,36,46,...)`), nunca cinza-neutro.

| Nível | Tratamento | Uso |
| --- | --- | --- |
| Cartão padrão | `0 1px 0 var(--line)` | painel, fichas em repouso |
| Cartão flutuante | `18px 22px 50px -24px rgba(22,36,46,.4)` | ficha de embarque inclinada |
| Hover de etapa | `0 12px 26px -18px rgba(22,36,46,.5)` + `translateY(-2px)` | card de etapa |
| Botão | `0 6px 18px -8px rgba(150,45,36,.7)` (vermelho) | CTA primário |
| Borda dupla do guia | `0 0 0 4px var(--card), 0 0 0 5px var(--stamp-soft)` + drop | guia da viagem final |
| Anel de foco | `0 0 0 3px var(--stamp-soft)` | inputs em foco |
| Glow ativo | `0 0 0 4px var(--ocean-soft)` pulsando (`glow`) | etapa "em pesquisa" |

## Shapes

| Token | Valor | Uso |
| --- | --- | --- |
| `--r-sm` | 5px | inputs, notas, blocos de JSON |
| `--r-md` | 9px | ficha de embarque, cartão do guia |
| `--r-lg` | 14px | cards de etapa, painel da sidebar |
| `--r-xl` | 20px | (reserva para painéis maiores) |
| `--r-full` | 999px | botão CTA, badges, carimbo de modo, barra de progresso |

### Geometria de assinatura
- **Cartões inclinados** (como postais colados): ficha `rotate(-1.1deg)`, guia `rotate(-.5deg)` (desfeitos em mobile).
- **Fita adesiva** (`::before`): retângulo `rgba(198,139,44,.3)` com borda `rgba(198,139,44,.45)`, levemente rotacionado, sobre a borda superior do cartão.
- **Carimbo de passaporte** (badge de modo): pílula com borda tracejada e leve rotação, como um selo aplicado à mão.

## Components

### Faixa promo
Tira fina superior em `navy`, texto Courier Prime maiúsculo `rgba(243,233,210,.72)`; `b` em latão.

### Navegação
Barra sticky `rgba(243,233,210,.88)` com `backdrop-filter: blur(8px)`, altura 70px, borda inferior `line`. Wordmark "Diário de Viagem *Tech Elite*" (DM Serif Display, *Tech Elite* itálico vermelho) + tag em Courier Prime.

### Badge de modo (carimbo de passaporte)
Pílula Courier Prime maiúscula, levemente rotacionada como um carimbo. Variantes:
- repouso: fundo `paper-2`, borda **tracejada** `line`
- `.mock`: fundo `stamp-soft`, texto `stamp-deep`
- `.live`: fundo `stamp`, texto branco

### Ficha de embarque (`.form-card`)
Cartão `card` inclinado com fita no topo, como um cartão de embarque / etiqueta de bagagem. Kicker em Courier Prime, labels em DM Serif Display itálico. Inputs com fundo `paper`, borda `line`; foco → borda vermelha + anel `stamp-soft`.

### Botão primário (`.btn-primary`)
Pílula vermelho-carimbo, texto branco em DM Serif Display 400 18px, sombra vermelha. Hover → `stamp-deep` + `translateY(-1px)`. Disabled → fundo `paper-2`, texto `ink-faint`, sem sombra.

### Barra de progresso
Trilho `paper-2` com borda `line`; preenchimento em gradiente `linear-gradient(90deg, stamp, brass)`, transição `cubic-bezier(.2,.8,.2,1)`.

### Card de etapa (`.agent`)
Número grande serifado (DM Serif Display) à esquerda, nome + meta, um **chip de motor** e um **selo de status** (Courier Prime) no canto. Estados via `data-state`:
- `pendente`: borda **tracejada**, fundo transparente, número em `line`, selo "aguardando embarque"
- `rodando`: borda azul-petróleo, fundo `#EFF5F2`, **glow pulsante**, número vermelho, selo azul "em pesquisa", spinner
- `concluido`: número em **latão**, selo `stamp-soft` com prefixo `✓` ("carimbado"), meta com resumo + duração (mono)
- `erro`: borda `stamp-deep`, selo vermelho-claro

### Chip de motor (`.engine`) — transparência da LLM
Cada card mostra **qual modelo de LLM aquele agente está usando** (`motor: <modelo>`),
preenchido a partir do campo `modelo` dos eventos do pipeline (ex.: `gpt-4o-mini` no modo
live, `mock (offline)` quando não há LLM). É uma pílula mono discreta (`paper-2` + fio
`line-soft`) com um **ponto indicador** (`.eng-dot`): cinza em repouso, azul **piscando**
quando o agente está rodando, latão quando concluído. O modelo em uso também aparece
globalmente no **carimbo de modo** da nav e em cada resultado na sidebar (`.res-eng`, `⚙ <modelo>`).

### Sidebar de resultados
Painel `card`. Cada resultado (`.res`) tem borda esquerda vermelha, título em DM Serif Display, resumo em ink-soft e um `<details>` com o JSON cru (Courier Prime, fundo `paper`).

### Guia da viagem — teaser + modal
Ao final do pipeline o guia **não** é renderizado inline na sidebar; em vez disso abre um
**modal** dedicado, mais formatado e completo. A sidebar guarda apenas um **teaser**
(`.guide-teaser`) — cartão de caderno de bordo compacto (borda dupla, fita, leve rotação) com o
destino e um botão **"Abrir guia ↗"** que reabre o modal a qualquer momento.

**Modal (`.modal-overlay` / `.modal`)**
- **Overlay**: tela cheia, `rgba(22,36,46,.55)` + `backdrop-filter: blur(5px)`, fade-in. Fecha ao clicar fora, no **✕**, no botão "Fechar" ou com **Esc**. Trava o scroll do body enquanto aberto.
- **Diálogo**: cartão de mapa `min(800px, 100%)`, `max-height: 90vh`, **borda dupla** (vermelha + anel `stamp-soft`), **fita adesiva** no topo, animação `pop` (sobe + escala). Conteúdo em `.modal-scroll` com rolagem.
- **Conteúdo rico** (agrega TODO o contexto do pipeline, não só o roteiro básico):
  - Kicker `✦ Guia da viagem ✦`, título grande (destino, em DM Serif Display), e o **pedido original** em itálico.
  - **Faixa de stats** (`.stat-box`): destino, viajantes (com crianças), dias/noites, orçamento estimado, ritmo e **motor (modelo)**.
  - **Duas colunas**: Roteiro dia a dia (`ol.steps`, algarismos itálicos vermelhos, com horários e links) e Informações práticas (`ul.dots`, marcador latão).
  - **Documentação** (nacional x internacional: RG/passaporte/visto/vacinas, callout vermelho); **Hospedagem** (hotéis com link e telefone); **Restaurantes & experiências** (telefone, site, link, callout latão); **Transporte & deslocamentos**; **Clima, mala & seguro/segurança**; **Links úteis**.
  - **Rodapé** com "Imprimir" (`window.print()`) e "Fechar".
- Em telas < 620px as duas colunas empilham.

## Motion

- **Entrada escalonada** (`rise`): cards sobem com fade; `animation-delay` = índice × 50ms.
- **Glow** (etapa ativa): anel azul-petróleo pulsando 1,4s.
- **Spinner**: rotação vermelha 0,7s.
- **Blink** (`.eng-dot`): ponto do chip de motor piscando enquanto o agente roda.
- **Modal**: overlay com `fade` (.25s) e diálogo com `pop` (.35s — sobe + escala).
- **Progresso/hover**: transições suaves com `cubic-bezier(.2,.8,.2,1)`.
- **Acessibilidade**: `@media (prefers-reduced-motion: reduce)` desliga todas as animações/transições.

## Do's & Don'ts

### Do
- Use **vermelho-carimbo** como único acento forte; **azul-petróleo** para o vivo (etapa em pesquisa, links) e **latão** para detalhes (fita, marcadores, número concluído).
- Mantenha o **grão de papel** e os fundos de mapa envelhecido — é o que dá a textura de caderno de viagem.
- Use **itálico** para ênfase e **Courier Prime maiúsculo** para etiquetas funcionais (clima de bilhete/carimbo).
- Preserve os detalhes táteis: fita adesiva, cartões inclinados como postais, carimbo de passaporte, borda dupla no guia.
- Sombras sempre quentes (base `rgba(22,36,46,...)` ou vermelha).

### Don't
- Não volte para fontes/layouts genéricos (Inter, Roboto, system, grids previsíveis).
- Não introduza tons frios saturados fora da paleta (roxo, magenta) — quebram o clima de mapa/viagem.
- Não use cinza neutro em sombras ou textos; tudo tende ao azul-marinho de tinta.
- Não endireite os cartões no desktop (a leve rotação de postal é assinatura) — só em telas estreitas.
- Não use emoji em excesso; aqui eles entram pequenos e discretos (ícone da etapa em opacidade reduzida).

## Responsive

| Largura | Mudanças |
| --- | --- |
| ≥ 980px | Hero 2 colunas; workspace pipeline + sidebar 390px; cartões inclinados |
| < 980px | Hero e workspace em 1 coluna; ficha de embarque **sem rotação**; sidebar deixa de ser sticky |
| < 560px | Pipeline em 1 coluna; campos de viajantes/datas empilhados |

## Known Gaps

- Sem dark mode definido (a estética é nativamente clara/papel de mapa).
- Estados de validação de formulário (erro/sucesso por campo) não especificados.
- DM Serif Display/Spectral dependem do Google Fonts; offline caem para `Georgia, serif`.
