# 📖 StoryForge — Editor de diálogos e histórias para jogos

![HTML](https://img.shields.io/badge/HTML-5-orange) ![CSS](https://img.shields.io/badge/CSS-3-blue) ![JS](https://img.shields.io/badge/JS-puro-yellow) ![zero dependências](https://img.shields.io/badge/dependências-zero-brightgreen) ![pt-BR](https://img.shields.io/badge/idioma-pt--BR-green)

Escreva os diálogos do seu jogo direto no navegador — falas, escolhas que ramificam a história e finais — e jogue a cena na hora, como se estivesse dentro do jogo. Sem instalar nada, sem servidor.

![Demonstração](assets/demo.gif)

## ✨ O que ele faz

- **Editor de nós** — cada nó é uma fala (personagem + expressão + texto), uma escolha (2 a 4 opções, cada uma levando a outro nó) ou um fim de cena. Criar, editar, excluir e ligar os nós.
- **5 personagens** — Lia, Yume, Tatsuya, Lari e o Narrador, com retratos desenhados por código no estilo pixel art da Lia e 5 expressões cada (neutra, feliz, surpresa, triste e brava).
- **Modo Jogar** — a cena como num jogo de verdade: retrato de quem está falando, caixa de diálogo, avançar com clique ou Espaço, escolhas clicáveis que seguem o ramo certo e tela de fim.
- **Árvore da cena** — lista de nós com as conexões (quem leva a quem) e aviso de nó órfão ou sem saída.
- **Estatísticas** — nº de nós, nº de finais, nº de escolhas e o caminho mais longo da cena.
- **Várias cenas** — salve quantas cenas quiser com nome, duplique ou exclua; tudo com autosave no navegador.
- **Exportar / importar** — JSON no formato próprio do StoryForge (`{app, version, scene, nodes}`) com validação, e roteiro em texto simples (.txt) para colar em outro lugar.
- **Cena de exemplo** — "Pôr do Sol na Vila": uma conversa curta e genérica da Lia com a Yume, com uma escolha que leva a dois finais diferentes. É só um exemplo para mostrar como funciona.

## 🚀 Como usar

1. Abra o site (ou o `index.html` direto no navegador — não precisa de servidor)
2. A cena de exemplo já abre pronta — clique em **▶ Jogar cena** para ver como fica no jogo
3. No editor, clique num nó para editar a fala, a expressão ou o destino; crie novos nós com **＋ Fala**, **＋ Escolha** ou **＋ Fim**
4. Salve a cena com outro nome em **＋ Nova cena** e exporte em JSON ou roteiro quando quiser guardar

![Editor com a cena de exemplo](assets/print-editor.png)
![Modo Jogar com uma escolha](assets/print-jogar.png)

## ⌨️ Atalhos

| Tecla / ação | O que faz |
|---|---|
| Clique na caixa de diálogo | Avançar para a próxima fala |
| `Espaço` | Avançar para a próxima fala |
| Clique numa opção | Seguir aquele ramo da história |
| Clique num nó | Selecionar o nó para editar |

## 🛠️ Como funciona

- **Arquivo único** (`index.html`), HTML + CSS + JS puro, **zero dependências**
- Cada cena é um grafo de nós: `fala` (texto + próximo nó), `escolha` (texto + opções com destino) e `fim` (texto de encerramento)
- O JSON exportado tem o formato próprio do StoryForge: `{app, version, name, startId, counter, nodes}`
- O roteiro .txt lista todos os nós da cena no formato `PERSONAGEM: fala`, `[ESCOLHA]` e `[FIM]`
- Os retratos são desenhados por código num canvas 16×16 (base de rosto por personagem + olhos e boca por expressão); a Lia usa o mesmo mapa 16×16 do PaletteForge/PixelForge
- Cenas e autosave vivem em `localStorage` (`storyforge_scenes_v1` e `storyforge_current_v1`)
- Nada é enviado para servidor nenhum — tudo acontece no seu navegador

## ✅ Verificação

Testado com Playwright + headless Chromium, **24/24 verificações, zero erros de JS**:

- cena de exemplo abre com 8 nós e estatísticas certas (8 nós, 2 finais, 1 escolha, caminho mais longo 6);
- mascote Lia desenhado (166 pixels opacos) e galeria com os 5 personagens;
- modo Jogar percorre o caminho certo: Lia → Yume → escolha → os dois ramos chegam a finais diferentes; Espaço também avança;
- criar/editar/excluir nó, ligar nó a um destino, aviso de nó órfão;
- export JSON válido (download real) e roteiro .txt com as falas e a escolha;
- import de JSON inválido rejeitado; import de JSON válido cria a cena;
- nova cena + autosave sobrevivem ao reload.

Prints e GIF acima são capturas reais do app rodando.

## ⚠️ Limites honestos

- O JSON é o **formato próprio do StoryForge** — não é o formato de uma engine específica (Godot, Ren'Py, RPG Maker); para usar numa engine é preciso converter.
- As cenas vivem **só nesse navegador** (localStorage) — trocar de navegador ou limpar os dados apaga tudo. Use o JSON para guardar.
- Os retratos são **desenhos em código**, não os sprites originais da Lia — servem para visualizar o diálogo, não para usar no jogo.
- O caminho mais longo é calculado sem repetir nós (ciclos não contam duas vezes).
- A cena de exemplo é genérica e não faz parte da história canônica do Lia Adventure.

## 💜 Feito com

StoryForge é parte da família Forge — feito para o fluxo de pixel art e música do Lia Adventure, junto com o [BeatForge](https://allyxzs.github.io/beatforge/) (beat maker), o [PixelForge](https://allyxzs.github.io/pixelforge/) (editor de pixel art), o [PaletteForge](https://allyxzs.github.io/paletteforge/) (extrator de paletas), o [TileForge](https://allyxzs.github.io/tileforge/) (mapas em tiles), o [SfxForge](https://allyxzs.github.io/sfxforge/) (efeitos sonoros) e o [PianoMagic](https://allyxzs.github.io/pianomagic/).

Feito com ♥ e JavaScript puro — suas histórias nunca saem do seu navegador.
