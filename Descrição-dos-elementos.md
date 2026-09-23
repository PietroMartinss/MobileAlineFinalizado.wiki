# Funcionalidades e implementações

## Carregamento de dados (comum a todas as telas)
Nenhuma tela contém texto de conteúdo fixo. Todas seguem o mesmo fluxo:

```text
Arquivo JSON → rootBundle.loadString() → jsonDecode() → List<dynamic>
   → fromJson() de cada modelo → List<Filme> / List<Ator> / List<Equipe>
   → FutureBuilder → Widgets da tela
```

Isso é feito pela classe `ServicoJson`, que expõe `carregarFilmes()`, `carregarElenco()` e `carregarEquipe()`. Cada tela chama o método correspondente dentro de um `FutureBuilder`, mostrando `CircularProgressIndicator` enquanto carrega e uma mensagem de erro caso a leitura falhe.

## Tela Inicial
Carrega `List<Filme>` e usa `snapshot.data!.first` para obter o único filme cadastrado. Os botões de navegação usam `Navigator.push(context, MaterialPageRoute(builder: (_) => Tela...()))` para abrir as telas de Informações, Elenco e Equipe (navegação simples, sem parâmetros).

**Print da tela:** `wiki/prints/tela-inicial.png` *(inserir após rodar o app)*

## Tela Informações
Implementada com `DefaultTabController` de 5 abas. Cada aba é montada por um método privado (`_abaEnredo`, `_abaDadosTecnicos`, `_abaHistoria`, `_abaProducao`, `_abaCuriosidades`), que recebe o objeto `Filme` já carregado e monta os `Text`/`Column` a partir dos atributos e listas do objeto. Na aba "Produção", o botão de site oficial usa o pacote `url_launcher` para abrir `filme.siteOficial` no navegador do dispositivo.

**Print da tela:** `wiki/prints/tela-informacoes.png` *(inserir após rodar o app)*

## Tela Elenco
Carrega `List<Ator>` e constrói um `Card` para cada ator com `.map().toList()`. Implementa a **navegação com parâmetro**: o botão "Ver detalhes" leva o objeto `Ator` já instanciado para a próxima tela, em vez de repetir a leitura do JSON:

```dart
Navigator.push(
  context,
  MaterialPageRoute(
    builder: (_) => TelaDetalhesAtor(ator: ator),
  ),
);
```

O botão "Site oficial" só aparece quando `ator.possuiSiteOficial()` retorna `true`, e abre o link com `url_launcher`.

**Print da tela:** `wiki/prints/tela-elenco.png` *(inserir após rodar o app)*

## Tela Detalhes do Ator
Recebe o `Ator` pelo construtor (`required this.ator`) — não faz nenhuma nova leitura de JSON. O método privado `_informacao(titulo, texto)` só desenha o bloco de texto quando o campo não é nulo/vazio (por isso campos opcionais como biografia ou curiosidade podem não aparecer para todos os atores). O botão de site oficial reaparece aqui, chamando `_abrirSite()`, que também usa `url_launcher`.

**Print da tela:** `wiki/prints/tela-detalhes-ator.png` *(inserir após rodar o app)*

## Tela Equipe
Carrega `List<Equipe>` e monta um `Card` para cada profissional, exibindo nome e função. É a tela mais simples do app em termos de widgets, mas segue o mesmo padrão de carregamento assíncrono via `FutureBuilder`.

**Print da tela:** `wiki/prints/tela-equipe.png` *(inserir após rodar o app)*

## Navegação externa
O pacote [`url_launcher`](https://pub.dev/packages/url_launcher) é usado em três pontos do app (Informações, Elenco e Detalhes do Ator) para abrir, no navegador padrão do dispositivo, os endereços salvos nos campos `siteOficial` dos JSONs.

## Vídeo da navegação completa
O vídeo deve mostrar, em uma gravação única, a sequência:

`Tela Inicial → Informações do filme (percorrendo as 5 abas) → voltar → Elenco → Ver detalhes de um ator → Site oficial (se houver) → voltar → Elenco → voltar → Equipe técnica`

**Link do vídeo:** *(inserir aqui o link do YouTube/Drive ou o caminho do arquivo no repositório, ex.: `wiki/video/navegacao-completa.mp4`)*