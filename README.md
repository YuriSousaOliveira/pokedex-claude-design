# A Pokédex

Registro nacional dos 1025 Pokémon montado como uma página única, com dados ao vivo da [PokéAPI](https://pokeapi.co) e visual do design system **Broadsheet** — tipografia serifada sobre papel, acentos ciano e magenta usados como cor spot.

É um experimento de design: uma Pokédex escrita como _Design Component_ (`.dc.html`), sem build, sem `node_modules`, sem framework instalado. Um arquivo de template, um de lógica, um runtime.

## O que tem dentro

**O índice** (coluna esquerda)

- Busca por nome, número (`0025`, `25`) ou tipo
- Filtro por geração — as 9, de Kanto a Paldea
- Filtro por raridade — lendários e míticos
- Filtro por tipo — os 18 tipos, em português
- Paginação incremental de 120 em 120 registros

**O relatório de campo** (coluna direita)

- Ficha do exemplar: categoria, descrição, altura, peso e geração
- Estatísticas-base com barras que trocam de cor acima de 100
- Cadeia evolutiva navegável — clique em qualquer estágio para abrir
- Treinadores conhecidos, cruzando ~30 elencos do anime e dos jogos
- Jogos em que a espécie aparece e outras da mesma linhagem de tipo
- Navegação anterior / próximo / exemplar ao acaso

**Quem é esse Pokémon?**

Minigame no diálogo: silhueta em preto, quatro alternativas, revelação com transição. Guarda acertos, sequência e recorde (o recorde persiste em `localStorage`). A fanfarra é sintetizada na hora com a Web Audio API — vinheta própria, não a do desenho, que é material protegido.

**Tema dia / noite**

Alterna via `data-tema` no `<html>`, sobrescrevendo os tokens do design system. A escolha fica salva em `localStorage`.

As descrições das 151 espécies de Kanto foram escritas à mão em português. Da geração II em diante a ficha cai no _flavor text_ original em inglês da PokéAPI, e o relatório sinaliza isso.

## Rodando

O runtime baixa React 18, ReactDOM e Babel standalone do unpkg (com SRI), e os dados vêm da PokéAPI — então precisa de internet. Sirva a pasta por HTTP em vez de abrir o arquivo direto, para evitar restrições de origem `file://`:

```bash
python3 -m http.server 8000
```

Depois abra <http://localhost:8000/Pokedex.dc.html>.

## Estrutura

```
Pokedex.dc.html   template + lógica do componente
support.js        dc-runtime compilado (React + Babel, gerado — não editar)
.thumbnail        capa do projeto (WebP)
_ds/broadsheet-.../
  styles.css               tokens e classes do design system
  _ds_bundle.js            bundle do DS (inclui os filtros de separação CMYK)
  _ds_manifest.json        manifesto de componentes e cards
  _adherence.oxlintrc.json regras de lint que barram hex e px crus
  readme.md                guia completo do Broadsheet
```

O `readme.md` do design system descreve o sistema inteiro e cita arquivos (`theme.json`, `foundations/`, `components/`, `templates/`) que não vieram para cá — só o bundle compilado e a folha de estilo foram vendorizados.

## Como o arquivo `.dc.html` funciona

O `support.js` é o `dc-runtime`: ele lê o documento, encontra o bloco `<x-dc>` e compila o template com React em tempo de execução.

- `<x-dc>` guarda o markup. `<helmet>` carrega a folha de estilo e o bundle do DS.
- O `<script type="text/x-dc">` guarda a lógica: uma `class Component extends DCLogic` com `state`, métodos e um `renderVals()` que devolve o objeto consumido pelo template.
- Interpolação com `{{ chave }}`, inclusive para handlers (`onClick="{{ goNext }}"`) e para objetos de estilo (`style="{{ p.rowStyle }}"`).
- Controle de fluxo por elemento: `<sc-if value="{{ ... }}">` e `<sc-for list="{{ ... }}" as="p">`.
- Props editáveis vêm do atributo `data-props`. Aqui existe uma: `tratamentoDaImagem`, com os valores `limpa` (padrão) e `halftone`, que aplica o retículo de jornal na arte oficial.

Uma ressalva: alguns elementos do template trazem um atributo `style-hover` que o runtime não interpreta — os hovers dessas linhas e cartões não têm efeito hoje. Para valer, precisam virar classe no `styles.css` ou estado no componente.

## Créditos

Dados e sprites: [PokéAPI](https://pokeapi.co) e [PokeAPI/sprites](https://github.com/PokeAPI/sprites). Ícones sugeridos pelo design system: [Phosphor](https://phosphoricons.com). Tipografia: Source Serif 4.

Pokémon é marca registrada da Nintendo, Game Freak e The Pokémon Company. Este é um projeto de estudo, sem vínculo nem endosso oficial.
