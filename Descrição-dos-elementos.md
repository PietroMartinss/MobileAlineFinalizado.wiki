# Descrição dos elementos

Para cada tela: finalidade (resumida), Widget de cada elemento visual, a classe/atributo/método associado, e a estrutura do(s) arquivo(s) JSON que alimentam o conteúdo.

---

## 1. Tela Inicial

**Finalidade:** apresentar o filme e servir de porta de entrada para o app.

| Elemento visual | Widget | Classe/atributo/método associado |
|---|---|---|
| Pôster | `Image.asset` | `Filme.imagem` |
| Título do filme | `Text` | `Filme.titulo` |
| Ano e duração | `Text` | `Filme.ano`, `Filme.duracao` |
| Botão "Informações do filme" | `ElevatedButton` (helper `_botao`) | `Navigator.push` → `TelaInformacoes` |
| Botão "Elenco" | `ElevatedButton` (helper `_botao`) | `Navigator.push` → `TelaElenco` |
| Botão "Equipe técnica" | `ElevatedButton` (helper `_botao`) | `Navigator.push` → `TelaEquipe` |
| Indicador de carregamento | `CircularProgressIndicator` | `FutureBuilder<List<Filme>>` (estado `ConnectionState.waiting`) |
| Mensagem de erro | `Text` | `snapshot.hasError` / `servico.carregarFilmes()` |

**JSON utilizado:** `assets/data/filme.json` (é uma lista com um único objeto; a tela usa `snapshot.data!.first`).

```json
[
  {
    "titulo": "string",
    "tituloOriginal": "string",
    "ano": 1986,
    "duracao": 101,
    "imagem": "assets/images/poster.jpg"
  }
]
```

---

## 2. Tela Informações

**Finalidade:** apresentar todo o conteúdo textual do filme organizado em abas.

| Elemento visual | Widget | Classe/atributo/método associado |
|---|---|---|
| Abas | `DefaultTabController`, `TabBar`, `Tab`, `TabBarView` | estrutura de interface (5 abas) |
| Pôster (cabeçalho) | `Image.asset` | `Filme.imagem` |
| Título e ano/duração (cabeçalho) | `Text` | `Filme.titulo`, `Filme.ano`, `Filme.duracao` |
| Aba "Enredo" | `Text` | `Filme.sinopse` |
| Aba "Dados técnicos" | `Column` + `Text` (mapeados) | `Filme.diretor`, `.genero`, `.roteiro`, `.diretorFotografia`, `.editor`, `.diretoraCasting`, `.designerProducao`, `.compositor` |
| Aba "História" | `Column` + `Text` (`.map`) | `Filme.historia` (`List<String>`) |
| Aba "Produção" | `Column` + `Text` (`.map`) | `Filme.produtores`, `.produtoresExecutivos`, `.figurinistas`, `.maquiagem` (todas `List<String>`) |
| Botão "Site oficial do filme" | `ElevatedButton.icon` | `Filme.siteOficial` + método `abrirSite()` |
| Aba "Curiosidades" | `Column` + `Text` (`.map`) | `Filme.curiosidades` (`List<String>`) |

**JSON utilizado:** `assets/data/filme.json` (mesmo arquivo da Tela Inicial, usando praticamente todos os campos do objeto `Filme`):

```json
[
  {
    "titulo": "string", "tituloOriginal": "string",
    "ano": 1986, "duracao": 101,
    "diretor": "string", "genero": "string",
    "sinopse": "string", "roteiro": "string",
    "historia": ["string"],
    "produtores": ["string"], "produtoresExecutivos": ["string"],
    "diretorFotografia": "string", "editor": "string",
    "diretoraCasting": "string", "designerProducao": "string",
    "figurinistas": ["string"], "compositor": "string",
    "maquiagem": ["string"], "curiosidades": ["string"],
    "imagem": "assets/images/poster.jpg", "siteOficial": "string"
  }
]
```

---

## 3. Tela Elenco

**Finalidade:** listar os integrantes do elenco em cartões e permitir navegar para os detalhes de cada um.

| Elemento visual | Widget | Classe/atributo/método associado |
|---|---|---|
| Lista de atores | `Column` construída a partir de `List<Ator>.map()` | `ServicoJson.carregarElenco()` |
| Cartão de cada ator | `Card` | objeto `Ator` |
| Foto | `CircleAvatar` (`backgroundImage`) | `Ator.imagem` |
| Nome | `Text` | `Ator.nome` |
| Personagem | `Text` | `Ator.personagem` |
| Descrição no filme | `Text` | `Ator.descricao` |
| Botão "Ver detalhes" | `TextButton.icon` | `Navigator.push` → `TelaDetalhesAtor(ator: ator)` *(navegação com parâmetro)* |
| Botão "Site oficial" (condicional) | `TextButton.icon` | `Ator.siteOficial` + `Ator.possuiSiteOficial()` + método `abrirSite(String)` |
| Indicador de carregamento / erro | `CircularProgressIndicator` / `Text` | `FutureBuilder<List<Ator>>` |

**JSON utilizado:** `assets/data/elenco.json` (lista de objetos, convertidos em `List<Ator>` por `Ator.fromJson()`):

```json
[
  {
    "nome": "string",
    "personagem": "string",
    "imagem": "assets/images/arquivo.jpg",
    "descricao": "string",
    "dataNascimento": "string ou null",
    "localNascimento": "string ou null",
    "biografia": "string ou null",
    "curiosidade": "string ou null",
    "siteOficial": "string (pode ser vazia)"
  }
]
```

---

## 4. Tela Detalhes do Ator

**Finalidade:** exibir em profundidade o ator selecionado na Tela Elenco (recebido via construtor, não recarregado do JSON).

| Elemento visual | Widget | Classe/atributo/método associado |
|---|---|---|
| Parâmetro recebido | construtor `TelaDetalhesAtor({required this.ator})` | objeto `Ator` enviado pela `TelaElenco` |
| Foto | `ClipRRect` + `Image.asset` | `Ator.imagem` |
| Nome | `Text` | `Ator.nome` |
| Personagem | `Text` | `Ator.personagem` |
| Participação em Labirinto | `Text` (helper `_informacao`) | `Ator.descricao` |
| Data de nascimento | `Text` (helper `_informacao`, condicional) | `Ator.dataNascimento` |
| Local de nascimento | `Text` (helper `_informacao`, condicional) | `Ator.localNascimento` |
| Biografia | `Text` (helper `_informacao`, condicional) | `Ator.biografia` |
| Curiosidade | `Text` (helper `_informacao`, condicional) | `Ator.curiosidade` |
| Botão "Site oficial" (condicional) | `ElevatedButton.icon` | `Ator.possuiSiteOficial()` + método `_abrirSite()` |

**JSON utilizado:** mesmo `assets/data/elenco.json` da Tela Elenco (nenhuma nova leitura de arquivo — o objeto já vem pronto pelo construtor).

---

## 5. Tela Equipe

**Finalidade:** listar os principais profissionais técnicos do filme e suas funções.

| Elemento visual | Widget | Classe/atributo/método associado |
|---|---|---|
| Ícone de cabeçalho | `Icon` (`Icons.groups`) | elemento fixo de interface |
| Lista da equipe | `Column` construída a partir de `List<Equipe>.map()` | `ServicoJson.carregarEquipe()` |
| Cartão de cada profissional | `Card` | objeto `Equipe` |
| Ícone do cartão | `Icon` (`Icons.person_outline`) | elemento fixo de interface |
| Nome | `Text` | `Equipe.nome` |
| Função | `Text` | `Equipe.funcao` |
| Indicador de carregamento / erro | `CircularProgressIndicator` / `Text` | `FutureBuilder<List<Equipe>>` |

**JSON utilizado:** `assets/data/equipe.json` (lista de objetos, convertida em `List<Equipe>` por `Equipe.fromJson()`):

```json
[
  { "nome": "string", "funcao": "string" }
]
```

---

## Resumo das classes envolvidas

| Classe | Atributos principais | Método(s) |
|---|---|---|
| `Filme` | título, ano, duração, diretor, sinopse, listas de produção e curiosidades, imagem, siteOficial | `Filme.fromJson()` |
| `Ator` | nome, personagem, imagem, descrição, dados biográficos opcionais, siteOficial | `Ator.fromJson()`, `possuiSiteOficial()` |
| `Equipe` | nome, função | `Equipe.fromJson()` |
| `ServicoJson` | — | `carregarFilmes()`, `carregarElenco()`, `carregarEquipe()` |### 