# Rumos e o Modern Web Guidance

Mudança local, ainda não publicada. Os guias aplicados do Modern Web Guidance foram os de accordion e conteúdo oculto pesquisável: `<details>` é amplamente disponível desde 2020 e mantém o texto no documento. Não há `name` exclusivo, polyfill nem título dentro do `<summary>`.

## O que mudou

Etapas da lista e grupos da barra lateral deixam de apagar o HTML ao recolher. O conteúdo fica dentro de `<details>`. O menu de ações da etapa continua um botão fora do `<summary>`, alinhado ao topo da etapa junto ao chevron mesmo quando o título quebra em várias linhas. O atalho da busca mostra `Ctrl K` e `⌘K` com rótulo acessível. O controle de visualização Mapa/Lista (`#viewModeBtn`) foi movido para a barra de ferramentas visível (e também disponível no menu `Filtros`), e `#toggleAllPhasesBtn` fica oculto fora do modo lista e mantém `aria-expanded` sincronizado.

Arquivos:

- `js/ui/roadmap.js` — `<details class="phase-details">` por etapa, escape de `phase.id`, visibilidade condicional e `aria-expanded` em `#toggleAllPhasesBtn`, alternância Mapa/Lista sincronizada
- `js/ui/sidebar.js` — grupos da lateral e da folha inferior em `<details>`
- `css/components.css` — resumo sem triângulo padrão, transição suave em `.phase-chev` e alinhamento de `.phase-menu` + `.phase-chev` em títulos multilinha
- `js/ui/cmdk.js` e `index.html` — rótulo do atalho e `#viewModeBtn` exposto na barra de ferramentas
- `sw.js` — cache `rumos-cache-v19`, mantendo os 43 assets válidos no `PRECACHE`

Não entrou: `closedby` (Safari ainda não suporta; o clique no fundo dos diálogos continua como está), reescrita do menu, do ⌘K e do observador de scroll, `toSorted` e animação com `::details-content`.

## Medido no navegador

- **Modo Mapa → Lista → Mapa**: no modo mapa inicial, `#viewModeBtn` aparece visível (`Modo: mapa`, `aria-pressed="false"`) e `#toggleAllPhasesBtn` fica oculto (`hidden: true`). Ao alternar para lista (`Modo: lista`, `aria-pressed="true"`), `#toggleAllPhasesBtn` aparece com `aria-expanded` sincronizado ao estado real das etapas (`false` quando todas recolhidas, `true` quando alguma ou todas abertas). Ao voltar para mapa (pelo botão ou pelo menu `Filtros`), `#toggleAllPhasesBtn` volta a ficar oculto.
- **Conteúdo pesquisável recolhido**: na trilha Front-end em modo lista, todos os 39 `.topic-node` permanecem no DOM mesmo com todas as 7 etapas `<details>` recolhidas; na trilha Git (medição anterior), `window.find` encontra tópicos e trilhas com os `<details>` fechados.
- **Títulos multilinha em 375px**: `.phase-menu` e `.phase-chev` alinhados no eixo Y com 8px de espaçamento e sem sobreposição ao título nem overflow horizontal.
- `npm run validate`: 52 trilhas válidas. `npm test`: 59 provas, 0 falhas.

## O que não foi medido

Barra de busca do navegador (`Ctrl+F`), leitor de tela real, Safari, Lighthouse e publicação no GitHub Pages.
