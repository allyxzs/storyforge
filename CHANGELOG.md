# Changelog — StoryForge

Todas as mudanças relevantes deste projeto são registradas aqui, em pt-BR.
O formato segue a ideia do [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/)
e o versionamento semântico. Sem datas inventadas: o README não registra a
data de lançamento da versão atual.

## [Não publicado]

### Acessibilidade

- Foco visível ao navegar pelo teclado: contorno de 3 px na cor de destaque
  do projeto (`:focus-visible` em botões, links e campos), para deixar claro
  qual controle está focado.

## [1.0.0]

Versão atual publicada (número `1.0.0` no formato JSON exportado pelo app).
Recursos conforme descrito no `README.md`:

- Editor de diálogos e histórias para jogos em arquivo único (`index.html`),
  HTML + CSS + JS puro, zero dependências e pt-BR.
- Editor de nós de fala (personagem + expressão + texto), de escolha (2 a 4
  opções, cada uma levando a outro nó) e de fim de cena, com criar, editar,
  excluir e ligar os nós.
- 5 personagens (Lia, Yume, Tatsuya, Lari e o Narrador) com retratos
  desenhados por código e 5 expressões cada.
- Modo Jogar: retrato de quem fala, caixa de diálogo, avançar com clique ou
  `Espaço`, escolhas clicáveis seguindo o ramo e tela de fim.
- Árvore da cena com as conexões e aviso de nó órfão ou sem saída, além de
  estatísticas (nós, finais, escolhas e caminho mais longo).
- Várias cenas salvas com nome, duplicar/excluir e autosave no navegador
  (`localStorage`).
- Exportar/importar JSON no formato próprio do StoryForge, com validação, e
  roteiro em texto simples (`.txt`).
- Cena de exemplo genérica "Pôr do Sol na Vila", com uma escolha que leva a
  dois finais diferentes.
