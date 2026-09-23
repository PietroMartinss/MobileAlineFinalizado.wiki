# Descrição dos elementos do protótipo

Detalhamento do protótipo original (3 telas): finalidade, Widget de cada elemento visual, classe/atributo/método associado e estrutura dos .JSON usados.

---

## 1. Tela Inicial

**Finalidade:** apresentar o filme e permitir o acesso às demais telas do protótipo.

| Elemento visual | Widget | Classe/atributo/método associado |
|---|---|---|
| Pôster | `Image.asset` | `Filme.imagem` |
| Título | `Text` | `Filme.titulo` |
| Título original | `Text` | `Filme.tituloOriginal` |
| Ano | `Text` (`filme.ano.toString()`) | `Filme.ano` |
| Botão "Informações do filme" | `ElevatedButton` | `Navigator.push` → `TelaInformacoes` |
| Botão "Elenco" | `ElevatedButton` | `Navigator.push` → `TelaElenco` |
| Indicador de carregamento | `CircularProgressIndicator` | `FutureBuilder<Filme>` (`ConnectionState.waiting`) |
| Mensagem de erro | `Text` | `snapshot.hasError` |

**JSON utilizado:** `assets/data/filme.json` — **neste protótipo é um único objeto**, não uma lista:

```json
{
  "titulo": "string",
  "tituloOriginal": "string",
  "ano": 1986,
  "duracao": 101,
  "diretor": "string",
  "genero": "string",
  "sinopse": "string",
  "curiosidades": ["string"],
  "imagem": "assets/images/poster.png",
  "siteOficial": "string"
}
```

Carregado por `ServicoJson.carregarFilme()`, que retorna `Future<Filme>` (objeto único, com `Filme.fromJson(dados)` recebendo o mapa direto do `jsonDecode`).

---

## 2. Tela Informações

**Finalidade:** apresentar dados técnicos, enredo e curiosidades do filme em uma única página rolável, com acesso ao site oficial.

| Elemento visual | Widget | Classe/atributo/método associado |
|---|---|---|
| Título do filme | `Text` | `Filme.titulo` |
| Rótulo "Dados técnicos" | `Text` (rótulo fixo de interface) | — |
| Ano | `Text('Ano: ${filme.ano}')` | `Filme.ano` |
| Duração | `Text('Duração: ${filme.duracao} minutos')` | `Filme.duracao` |
| Diretor | `Text('Diretor: ${filme.diretor}')` | `Filme.diretor` |
| Gênero | `Text('Gênero: ${filme.genero}')` | `Filme.genero` |
| Rótulo "Enredo" | `Text` (rótulo fixo de interface) | — |
| Sinopse | `Text` | `Filme.sinopse` |
| Rótulo "Curiosidades" | `Text` (rótulo fixo de interface) | — |
| Lista de curiosidades | `Column` + `Text` (via `.map`) | `Filme.curiosidades` (`List<String>`) |
| Botão "Site oficial do filme" | `ElevatedButton.icon` | `Filme.siteOficial` + método `abrirSite(String)` |
| Indicador de carregamento / erro | `CircularProgressIndicator` / `Text` | `FutureBuilder<Filme>` |

**JSON utilizado:** o mesmo `assets/data/filme.json` da Tela Inicial (objeto único), usando praticamente todos os seus campos.

---

## 3. Tela Elenco

**Finalidade:** listar os atores do filme, com foto, personagem, descrição e, quando existir, link para o site oficial do ator.

| Elemento visual | Widget | Classe/atributo/método associado |
|---|---|---|
| Lista de atores | `ListView.builder` | `List<Ator>` via `ServicoJson.carregarElenco()` |
| Cartão de cada ator | `Card` | objeto `Ator` |
| Foto | `CircleAvatar` (`backgroundImage`) | `Ator.imagem` |
| Nome | `Text` | `Ator.nome` |
| Personagem | `Text('Personagem: ${ator.personagem}')` | `Ator.personagem` |
| Descrição | `Text` | `Ator.descricao` |
| Botão "Site oficial" (condicional) | `TextButton.icon` | `Ator.siteOficial` + `Ator.possuiSiteOficial()` + método `abrirSite(String)` |
| Indicador de carregamento / erro | `CircularProgressIndicator` / `Text` | `FutureBuilder<List<Ator>>` |

> Neste protótipo não existe botão "Ver detalhes" nem uma tela separada de detalhes do ator — todo o conteúdo do ator aparece no próprio cartão da lista. A tela de detalhes (com navegação por parâmetro) só foi criada na versão final.

**JSON utilizado:** `assets/data/elenco.json` (lista de objetos), convertido em `List<Ator>` por `Ator.fromJson()`:

```json
[
  {
    "nome": "string",
    "personagem": "string",
    "imagem": "assets/images/poster.png",
    "descricao": "string",
    "siteOficial": "string ou null"
  }
]
```

---

## Resumo das classes do protótipo

| Classe | Atributos | Método(s) |
|---|---|---|
| `Filme` | titulo, tituloOriginal, ano, duracao, diretor, genero, sinopse, curiosidades, imagem, siteOficial | `Filme.fromJson()` |
| `Ator` | nome, personagem, imagem, descricao, siteOficial | `Ator.fromJson()`, `possuiSiteOficial()` |
| `ServicoJson` | — | `carregarFilme()` *(retorna um único `Filme`)*, `carregarElenco()` |

Não há classe `Equipe` nem arquivo `equipe.json` nesta etapa do projeto.