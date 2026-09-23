# Wiki — Labirinto: A Magia do Tempo (App)

Wiki do aplicativo Flutter desenvolvido sobre o filme **Labirinto: A Magia do Tempo** (*Labyrinth*, 1986, dir. Jim Henson).

O aplicativo é orientado a objetos: todo o conteúdo exibido nas telas (dados do filme, elenco e equipe técnica) é carregado de arquivos JSON e convertido em objetos Dart antes de ser exibido pelos Widgets — nenhum texto de conteúdo é digitado diretamente na interface.

## Páginas

1. [Dados do filme](01-Dados-do-filme.md)
2. [Protótipo](02-Prototipo.md)
3. [Descrição dos elementos](03-Descricao-dos-elementos.md)
4. [Funcionalidades e implementações](04-Funcionalidades-e-Implementacoes.md)
5. [Referências](05-Referencias.md)

## Estrutura geral do projeto

```text
lib/
 ├── main.dart
 ├── modelos/
 │    ├── filme.dart      → classe Filme
 │    ├── ator.dart       → classe Ator
 │    └── equipe.dart     → classe Equipe
 ├── servicos/
 │    └── servico_json.dart → classe ServicoJson (carrega os JSON)
 └── telas/
      ├── tela_inicial.dart
      ├── tela_informacoes.dart
      ├── tela_elenco.dart
      ├── tela_detalhes_ator.dart
      └── tela_equipe.dart

assets/
 ├── data/   → filme.json, elenco.json, equipe.json
 └── images/ → pôster e fotos do elenco
```