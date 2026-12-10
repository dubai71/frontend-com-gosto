---
name: frontend-com-gosto
description: Frontend com gosto, sem cara de template gerado por IA. Use ao criar ou revisar site, landing page, painel, dashboard ou componente; quando o resultado parecer genérico; ou quando pedirem hierarquia, tipografia, cor e espaçamento melhores. Qualquer stack.
---

# frontend-com-gosto

Interface genérica quase nunca é falta de enfeite. É decisão que ninguém tomou:
a fonte que veio por padrão, o gradiente que todo mundo usa, três cards iguais,
o mesmo respiro em tudo, cada tela com a mesma forma. Esta skill obriga a decidir
antes de desenhar, escrever a decisão e conferir o resultado renderizado.

## Antes de desenhar

Responda em cinco linhas, por escrito:

1. **O que é** — a tela ou o produto, numa frase.
2. **Para quem** — quem usa, em que aparelho, com que pressa.
3. **O que se entende em 5 segundos** — uma coisa só.
4. **A ação que conta** — o clique que vale.
5. **A prova que existe** — dado, foto ou print real. Sem prova, corta a seção.
   Número inventado para preencher layout é proibido.

Se o projeto já tem sistema de design, tokens ou uma tela aprovada, eles mandam.
Reaproveite os nomes e os valores existentes. Nunca monte um segundo sistema ao
lado do primeiro, e nunca "melhore" o que já foi aprovado sem pedir.

## Hierarquia

- Uma coisa manda em cada tela: o número, a frase ou a ação principal. Todo o
  resto é coadjuvante e precisa parecer coadjuvante.
- Tamanho, peso e cor dizem a ordem de leitura. Se dois elementos têm o mesmo
  peso visual, o olho não sabe por onde começar — e desiste.
- Um único bloco cheio na cor de ação por tela. Se tudo chama atenção, nada chama.
- Título diz o que a tela é. Subtítulo diz o que fazer nela. Rótulo curto em
  maiúsculas só quando ajuda a localizar, não como decoração em toda seção.

```css
/* antes: tudo do mesmo tamanho, tudo competindo */
h1 { font-size: 24px; font-weight: 600; }
.card p { font-size: 16px; color: #555; }
.btn { background: linear-gradient(90deg, #7c3aed, #2563eb); }

/* depois: uma voz manda, o resto recua */
h1 { font-size: clamp(32px, 5vw, 56px); font-weight: 650; letter-spacing: -0.02em; }
.card p { font-size: 15px; color: var(--ink-2); }
.btn { background: var(--action); } /* uma cor de ação, sólida */
```

## Tipografia

- No máximo duas famílias: uma para título, uma para texto. Mono só para código
  e número que precisa alinhar.
- Escala com razão fixa (1,25 funciona bem) a partir do corpo de 15–17px.
  Tamanho fora da escala precisa de motivo escrito.
- Título grande pede tracking levemente negativo. Rótulo em maiúsculas pede
  tracking positivo. Número em tabela pede `font-variant-numeric: tabular-nums`.
- Linha de leitura entre 45 e 75 caracteres. Parágrafo que atravessa a tela
  inteira ninguém lê.
- Texto de leitura nunca abaixo de 15px. 12–13px é para rótulo e metadado.

## Cor

- Cor por papel, não por nome bonito: `--bg`, `--surface`, `--ink`, `--ink-2`,
  `--line`, `--action`, e os estados `--ok`, `--warn`, `--error`. Tema escuro
  redefine os mesmos papéis; componente nenhum sabe qual tema está ativo.
- Uma cor de ação por contexto. O resto é neutro com temperatura: cinza quente
  ou frio, escolhido de propósito, não o cinza padrão do framework.
- Gradiente roxo-azul, vidro fosco e brilho neon são os três sinais mais rápidos
  de "gerado por IA". Só entram se o produto pedir explicitamente — e aí entram
  com parcimônia, num lugar só.
- Contraste mínimo: 4,5:1 para texto, 3:1 para elemento grande. Nos dois temas,
  medido, não estimado no olho.

```css
:root {
  --bg: #faf8f5;        /* neutro quente, escolhido */
  --surface: #ffffff;
  --ink: #1c1917;
  --ink-2: #57534e;
  --line: #e7e2da;
  --action: #c2410c;    /* a única cor que pede clique */
  --ok: #15803d; --warn: #b45309; --error: #b91c1c;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #171412; --surface: #211d1a; --ink: #f5f0ea;
    --ink-2: #b8ada2; --line: #38312b; --action: #fb923c;
  }
}
```

## Espaçamento e grade

- Base de 8px. Respiro dentro do componente é menor que respiro entre
  componentes, que é menor que respiro entre seções. Essa diferença é o que
  agrupa e separa sem precisar de caixa em volta de tudo.
- Ritmo: espaço simples quando o assunto continua, o dobro quando muda, o triplo
  na virada de capítulo. Todas as seções com o mesmo padding é sinal de template.
- Grade de 12 colunas com arranjos desiguais (8/4, 7/5, 4/8). Metade/metade só
  quando os dois lados valem o mesmo.
- Espaço vazio não é defeito. Não preencha buraco mudando a estrutura, somando
  card ou espalhando o texto. Se sobra espaço, ou o conteúdo está fraco, ou o
  respiro está certo e você está com medo dele.

## Componentes e estados

- Card é para coisa que se move junta: uma pessoa, um item, uma ação. Lista é
  lista, tabela é tabela. Card dentro de card, nunca.
- Sombra macia **ou** borda de 1px para separar superfície. As duas juntas
  pesam e denunciam pressa.
- Todo elemento interativo tem: repouso, hover, foco visível (anel de 2px),
  ativo, desabilitado. Botão sem estado de foco é botão quebrado para quem
  navega por teclado.
- Toda tela tem: carregando, vazio, erro e cheio. Estado vazio diz o que fazer
  em seguida, não só "nenhum item encontrado".
- Alvo de toque mínimo de 44px. A ação principal é o maior alvo da tela.
- Ícone de uma biblioteca só, mesmo traço, mesmo tamanho óptico. Emoji como
  ícone de interface: nunca.
- Animação curta e com função (confirmar, orientar, revelar). E some por
  completo com `prefers-reduced-motion: reduce`.

## Imagem

- Imagem real quando existe: foto do produto, print da tela, dado do gráfico.
- Sem imagem real, ou desenho feito em código, ou nada. Banco de imagem com
  gente sorrindo para a câmera não prova nada e todo mundo reconhece.
- Cada imagem com função própria. Repetir a mesma foto em seções diferentes
  para "preencher" é o tipo de coisa que o visitante percebe sem saber nomear.

## O que evitar — lista de reprovação

Se aparecer qualquer item, corrige antes de entregar:

- [ ] Gradiente roxo-azul, vidro fosco ou glow sem pedido explícito
- [ ] Três cards iguais com ícone, título e duas linhas genéricas
- [ ] Todo bloco com o mesmo padding e o mesmo raio de canto
- [ ] Dois ou mais botões primários competindo na mesma tela
- [ ] Texto de leitura abaixo de 15px ou contraste abaixo de AA
- [ ] Emoji fazendo papel de ícone
- [ ] Número, depoimento ou logo de cliente inventado
- [ ] Card dentro de card; sombra e borda juntas no mesmo elemento
- [ ] Rolagem horizontal em 360px
- [ ] Estado vazio, de erro ou de carregamento faltando
- [ ] Fonte padrão do framework sem nenhuma decisão tipográfica
- [ ] Seção que existe só porque "landing page tem essa seção"

## Conferir de verdade

Não declare pronto sem olhar renderizado:

1. Abra em 360px, 390px e largura de desktop. Claro e escuro.
2. Confira: rolagem horizontal, texto cortado, alvo de toque, contraste,
   foco visível navegando por Tab.
3. Leia a tela como visitante: em 5 segundos, entendeu o que é e onde clica?
4. Passe a lista de reprovação item por item olhando a tela, não o código.

Não deu para abrir navegador? Diga isso com todas as letras. "Testado" sem ter
olhado é a versão em texto do design genérico.
