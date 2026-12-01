# Rumos e o Modern Web Guidance

Mudança local, ainda não publicada e sem commit. O guia usado foi o de accordion e o de conteúdo oculto pesquisável do Modern Web Guidance: `<details>` é amplamente disponível desde 2020 e mantém o texto no documento. Não há `name` exclusivo, polyfill, nem título dentro do `<summary>`.

## O que mudou

Etapas da lista e grupos da barra lateral deixam de apagar o HTML ao recolher. O conteúdo fica dentro de `<details>`. O menu de ações da etapa continua um botão fora do `<summary>`. O atalho da busca mostra Ctrl+K e ⌘K; o código já abria a busca com Control ou Command, não com a tecla Windows.

Arquivos:

- `js/ui/roadmap.js` — `<details class="phase-details">` por etapa; o bloco de tópicos não depende mais de estar recolhida
- `js/ui/sidebar.js` — grupos da lateral e da folha inferior
- `css/components.css` — resumo sem o triângulo padrão, chevron e o botão de ações
- `js/ui/cmdk.js` e `index.html` — rótulo do atalho
- `sw.js` — cache `rumos-cache-v18`, para o navegador não continuar servindo o JavaScript anterior

Não entrou: `closedby` (Safari ainda não suporta; o clique no fundo dos diálogos continua como está), reescrita do menu, do ⌘K e do observador de scroll, `toSorted` e animação com `::details-content`.

## Medido no navegador

Trilha Git, nível iniciante, 8 h por semana, modo lista, janela larga. A frase longa da descrição de “Commit” não aparece no cartão nem aberto nem fechado; a comparação usa o que o cartão realmente desenha.

Antes, com o JavaScript que removia o nó (`803f4a3`):

- Aberto: 12 `.topic-node`
- Depois de “Recolher todas”: 0 `.topic-node`, 0 `<details>`, o rótulo passou a “Abrir todas”
- Barra lateral visível, grupos fechados: 0 `.sidebar-item`. O HTML não continha “Front-end”. `window.find("Front-end")` devolveu falso

Depois:

- Aberto: 12 `.topic-node`
- “Recolher todas”: continuam 12 `.topic-node`, dentro de 4 `<details>` fechados. O título “Conflito” está só num tópico, não no resumo. `window.find("Conflito")` devolveu verdadeiro e os 4 `<details>` seguiram fechados
- Grupos fechados: 52 `.sidebar-item` em 3 `<details>`. O HTML contém “Front-end”. `window.find("Front-end")` devolveu verdadeiro

`npm test`: 59 provas, nenhuma falha. `npm run validate`: 52 trilhas válidas.

## O que não foi medido

A barra de busca do navegador (Ctrl+F), não só `window.find`. Leitor de tela. Safari. Lighthouse. O site publicado: nada foi para o GitHub.
