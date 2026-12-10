# frontend-com-gosto

Skill de frontend anti-slop para agentes de código: hierarquia, tipografia,
cor, espaçamento e estados decididos antes de desenhar — para a interface parar
de parecer template gerado por IA.

[English version](README.en.md)

## O problema

Agente de código sem direção de design entrega sempre a mesma tela: fonte padrão,
gradiente roxo-azul, três cards iguais, o mesmo respiro em tudo, nenhum estado
vazio. Não é falta de capacidade do modelo. É falta de decisão registrada.

## O que a skill faz

Ao ser carregada, o agente passa a trabalhar assim:

1. Responde cinco perguntas antes de desenhar: o que é, para quem, o que se
   entende em 5 segundos, qual é a ação que conta e qual prova real existe.
2. Define cor por papel (`--bg`, `--surface`, `--ink`, `--action`...), uma cor
   de ação só, escala tipográfica com razão fixa e espaçamento em base de 8px.
3. Monta cada tela com uma hierarquia clara: uma coisa manda, o resto recua.
4. Cobre os estados que template esquece: carregando, vazio, erro, foco visível.
5. Confere renderizado em 360px, 390px e desktop, claro e escuro, e passa uma
   lista de reprovação antes de dizer que terminou.

## Como usar

Copie `SKILL.md` para a pasta de skills do seu agente (Claude Code, Codex ou
qualquer agente que leia skills em Markdown) ou cole o conteúdo nas instruções
do projeto (`AGENTS.md`, `CLAUDE.md` ou equivalente).

Depois peça normalmente:

> Cria a landing page do meu produto usando a frontend-com-gosto.

> Essa tela está com cara de IA. Revisa com a frontend-com-gosto.

## Exemplo

Antes — tudo compete, nada manda:

```css
h1 { font-size: 24px; font-weight: 600; }
.btn { background: linear-gradient(90deg, #7c3aed, #2563eb); }
```

Depois — uma voz manda, uma cor pede o clique:

```css
h1 { font-size: clamp(32px, 5vw, 56px); letter-spacing: -0.02em; }
.btn { background: var(--action); }
```

Veja `examples/antes-depois.html` para a comparação completa num arquivo só,
sem dependência: abra no navegador e alterne entre as duas versões.

## Arquivos

- `SKILL.md` — a skill em si, pronta para instalar
- `examples/antes-depois.html` — antes/depois renderizável
- `examples/tokens.css` — ponto de partida de tokens por papel, claro e escuro

## Licença

MIT. Use, copie e adapte.
