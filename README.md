# Desinteligência Humana — apresentação (IA × IHC)

Apresentação com estilo e transições inspirados em [huyml.co](https://huyml.co/): um clique faz o robô empurrar a parede
preta e revelar a capa; cada slide aparece em tela cheia e, na troca, a câmera se afasta até a pilha 3D de cartões,
gira até o próximo e aproxima de novo.
Site estático: abra `index.html` no navegador (funciona offline) ou publique a pasta na Vercel sem configuração.

| Tecla / gesto | Ação |
|---|---|
| → · ↓ · espaço · rolar o mouse | próximo slide |
| ← · ↑ · rolar para cima | slide anterior |
| O | visão geral em blocos (clique num cartão para abrir) |
| L | visão geral em lista: a gaveta com detalhes e lista ao redor; ← → passam de cartão, Enter ou clique abre |
| Esc | fecha a visão geral |
| F | tela cheia |
| Home / End | primeiro / último slide |

## Duas versões

- `index.html` — **resumida**, para apresentar: pouco texto, uma ideia por slide. Cada slide tem uma etiqueta
  "ver completo ↗" que abre o mesmo slide em `completo.html#N`.
- `completo.html` — **completa**, com todo o texto do trabalho. O botão "Resumo" volta para a resumida.

As duas usam o mesmo `app.js` e `style.css` (mesmas animações). Ao mudar um slide, mude nas duas;
o número do slide (`#N`) precisa bater entre elas. O PDF (`baixar.html`) é gerado a partir da versão completa.

As seções à esquerda, os itens do Sumário, a lista da direita e os cartões vizinhos são clicáveis.
A URL guarda o slide atual (`index.html#6`).

Cada slide é um `<article class="cartao">` em `index.html`. Os atributos `data-*` alimentam o que fica ao redor da pilha:
`data-titulo`, `data-categoria` e `data-desc` (lista da direita), `data-detalhes` (pares `Rótulo|Valor;…` à esquerda),
`data-secao` (seção destacada) e `data-cores` (os três quadradinhos). O conteúdo de cada cartão é desenhado em 1200 × 675 px e escalado.

## PDF

`baixar.html` monta todos os slides como páginas (lendo o próprio `index.html`) e oferece o download de
`desinteligencia-humana.pdf` ou a impressão pelo navegador (uma página 16:9 por slide). Depois de mudar os
slides, gere o PDF de novo com um servidor local rodando na pasta (`python3 -m http.server 8765`):

```
google-chrome --headless=new --no-pdf-header-footer --virtual-time-budget=6000 \
  --print-to-pdf=desinteligencia-humana.pdf http://127.0.0.1:8765/baixar.html
```

## Licença

Este projeto tem licença dupla: você pode usá-lo sob a **Apache 2.0** ([LICENSE-APACHE](LICENSE-APACHE))
**ou** sob a **MIT** ([LICENSE-MIT](LICENSE-MIT)), como preferir.
