# Pokédex — MapaDev Week

Uma Pokédex interativa feita com HTML, CSS e JavaScript puro durante a **MapaDev Week** (março de 2022), um evento gratuito para quem está começando em desenvolvimento web.

## O que faz

- Mostra uma lista de Pokémon (Pikachu, Bulbasaur, Charmander, Squirtle, Gengar, Dragonite e outros)
- Ao clicar em um Pokémon da lista, abre o cartão dele com tipo, status (HP, ataque, defesa, velocidade) e habilidades
- Layout responsivo para celular e computador

## Tecnologias

- HTML5
- CSS3 (arquivos separados por responsabilidade: reset, global, cartão, listagem e responsivo)
- JavaScript (manipulação do DOM e eventos de clique, sem bibliotecas)
- Fonte Poppins (Google Fonts)

## Como rodar

Não precisa instalar nada.

1. Clone o repositório:
   ```bash
   git clone https://github.com/victordev20/mapadev-week-pokedex.git
   ```
2. Abra o arquivo `index.html` no navegador.

## Estrutura

```
index.html
src/
  css/       estilos da página
  imagens/   imagens dos Pokémon
  js/
    index.js lógica de troca de cartões
```

## Como funciona o JavaScript

O `index.js` seleciona todos os itens da listagem e os cartões. Quando um item é clicado:

1. Remove a classe `aberto` do cartão que está visível
2. Usa o `id` do item clicado para encontrar o cartão correspondente (`cartao-<id>`) e adiciona `aberto` nele
3. Move a classe `ativo` para o item selecionado na lista

## Autor

Feito por João Victor ([@victordev20](https://github.com/victordev20)).

Pokémon e os nomes relacionados são marcas da Nintendo, Game Freak e The Pokémon Company. Este é um projeto de estudo, sem fins comerciais.
