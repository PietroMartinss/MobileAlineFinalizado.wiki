# 2. Protótipo

protótipo idealizado diretamente no flutter para facilitar melhorias futuras.

## 2.1 Tela Inicial

<img width="725" height="951" alt="12" src="https://github.com/user-attachments/assets/50d18027-6c7c-4c92-8cb0-b9cf90a2eeb3" />


### Finalidade da tela

A Tela Inicial é a primeira tela apresentada ao usuário. Sua finalidade é apresentar o filme e permitir o acesso às principais áreas do aplicativo.

### Widgets utilizados

| Elemento visual | Widget utilizado | Onde é utilizado | Classe, atributo ou método associado |
|---|---|---|---|
| Estrutura da tela | `Scaffold` | Estrutura principal da tela | `TelaInicial` |
| Barra superior | `AppBar` | Parte superior da tela | `TelaInicial` |
| Título do filme | `Text` | Abaixo da barra superior | `Filme.titulo` |
| Pôster | `Image.asset` | Área central da tela | `Filme.imagem` |
| Título original | `Text` | Abaixo do pôster | `Filme.tituloOriginal` |
| Ano de lançamento | `Text` | Abaixo do título original | `Filme.ano` |
| Organização vertical | `Column` | Corpo da tela | `TelaInicial` |
| Centralização | `Center` | Corpo da tela | `TelaInicial` |
| Espaçamento | `SizedBox` | Entre os elementos | `TelaInicial` |
| Rolagem | `SingleChildScrollView` | Corpo da tela | `TelaInicial` |
| Botão de informações | `ElevatedButton` | Área inferior da tela | `Navigator.push()` |
| Botão de elenco | `ElevatedButton` | Área inferior da tela | `Navigator.push()` |

### Dados utilizados

Os textos e a imagem apresentados na tela são obtidos do objeto `Filme`, criado a partir dos dados presentes no arquivo `filme.json`.

---

## 2.2 Tela de Informações

<img src="https://github.com/user-attachments/assets/e6c9f7af-608c-48e9-8a43-d203c173056c" />

### Finalidade da tela

A Tela de Informações apresenta os principais dados do filme, permitindo consultar seu enredo, dados técnicos, produção e curiosidades.

### Widgets utilizados

| Elemento visual | Widget utilizado | Onde é utilizado | Classe, atributo ou método associado |
|---|---|---|---|
| Estrutura da tela | `Scaffold` | Estrutura principal da tela | `TelaInformacoes` |
| Barra superior | `AppBar` | Parte superior da tela | `TelaInformacoes` |
| Pôster | `Image.asset` | Parte superior do conteúdo | `Filme.imagem` |
| Título | `Text` | Abaixo da imagem | `Filme.titulo` |
| Seção de enredo | `Text` | Área de enredo | `Filme.sinopse` |
| Dados técnicos | `Text` | Área de dados técnicos | Atributos de `Filme` |
| Ano | `Text` | Dados técnicos | `Filme.ano` |
| Duração | `Text` | Dados técnicos | `Filme.duracao` |
| Diretor | `Text` | Dados técnicos | `Filme.diretor` |
| Gênero | `Text` | Dados técnicos | `Filme.genero` |
| Produção | `Text` | Área de produção | Atributos de `Filme` |
| Curiosidades | `Text` | Área de curiosidades | `Filme.curiosidades` |
| Organização dos conteúdos | `Column` | Corpo da tela | `TelaInformacoes` |
| Blocos de informações | `Card` | Ao redor dos grupos de informações | `TelaInformacoes` |
| Rolagem | `SingleChildScrollView` | Corpo da tela | `TelaInformacoes` |
| Centralização | `Center` | Imagem e conteúdos centralizados | `TelaInformacoes` |
| Espaçamento | `SizedBox` | Entre os conteúdos | `TelaInformacoes` |
| Site oficial | `ElevatedButton` | Área inferior das informações | `Filme.siteOficial` |
| Acesso externo | Método | Ao pressionar o botão do site | `abrirSite()` |

### Dados utilizados

Todo o conteúdo da tela é obtido do objeto `Filme`, que é criado a partir do arquivo `filme.json`.

---

## 2.3 Tela de Elenco

<img src="https://github.com/user-attachments/assets/0cf48b09-4d05-4357-a599-40b402290353" />


### Finalidade da tela

A Tela de Elenco apresenta os participantes do filme em uma lista. Cada participante possui informações resumidas e pode ser selecionado para consultar informações mais detalhadas.

### Widgets utilizados

| Elemento visual | Widget utilizado | Onde é utilizado | Classe, atributo ou método associado |
|---|---|---|---|
| Estrutura da tela | `Scaffold` | Estrutura principal da tela | `TelaElenco` |
| Barra superior | `AppBar` | Parte superior da tela | `TelaElenco` |
| Lista de participantes | `ListView.builder` | Corpo da tela | `List<Ator>` |
| Item do participante | `Card` | Cada participante da lista | `Ator` |
| Imagem | `Image.asset` | Lado esquerdo de cada item | `Ator.imagem` |
| Nome | `Text` | Ao lado da imagem | `Ator.nome` |
| Personagem | `Text` | Abaixo do nome | `Ator.personagem` |
| Descrição | `Text` | Abaixo do personagem | `Ator.descricao` |
| Organização horizontal | `Row` | Dentro de cada item | `Ator` |
| Organização vertical | `Column` | Área textual de cada item | `Ator` |
| Espaçamento interno | `Padding` | Dentro dos cards | `TelaElenco` |
| Espaçamento | `SizedBox` | Entre imagem e informações | `TelaElenco` |
| Botão de detalhes | `ElevatedButton` | Em cada participante | `Navigator.push()` |

### Dados utilizados

Os participantes são carregados do arquivo `elenco.json` e transformados em objetos da classe `Ator`.

A lista de objetos `Ator` é utilizada pelo `ListView.builder` para gerar cada participante apresentado na tela.

### Navegação com parâmetro

Ao selecionar um participante, o objeto correspondente é enviado para a tela de detalhes:

`TelaDetalhesAtor(ator: ator)`

Dessa forma, a tela de detalhes recebe o objeto `Ator` selecionado e apresenta suas informações.

---

## 2.4 Fluxo de Navegação

(image)

### Navegação entre as telas

| Origem | Destino | Método utilizado |
|---|---|---|
| Tela Inicial | Tela de Informações | `Navigator.push()` |
| Tela Inicial | Tela de Elenco | `Navigator.push()` |
| Tela de Elenco | Tela de Detalhes do Ator | `Navigator.push()` |
| Tela de Detalhes do Ator | Tela de Elenco | `Navigator.pop()` |
| Tela de Informações | Site oficial | `abrirSite()` |
| Tela de Detalhes do Ator | Site oficial do participante | `abrirSite()` |

A navegação entre telas utiliza o `Navigator` do Flutter. Na navegação para os detalhes do ator, o objeto `Ator` selecionado é enviado como parâmetro.

---

## 2.5 Origem dos Dados

Todo o conteúdo apresentado pelo aplicativo deve ser obtido a partir dos arquivos JSON. Os dados são transformados em objetos das classes utilizadas pelo aplicativo.

### Arquivo do filme

O arquivo `filme.json` contém os dados relacionados ao filme.

Os dados são carregados pela classe `ServicoJson` e transformados em um objeto da classe `Filme` através do método `Filme.fromJson()`.

### Arquivo do elenco

O arquivo `elenco.json` contém uma lista de participantes.

Os dados são carregados pela classe `ServicoJson` e cada objeto do JSON é transformado em uma instância da classe `Ator` através do método `Ator.fromJson()`.

### Classes utilizadas

| Classe | Função |
|---|---|
| `Filme` | Representar os dados do filme. |
| `Ator` | Representar os dados de cada participante. |
| `ServicoJson` | Carregar os arquivos JSON e transformar os dados em objetos. |

---

## 2.6 Estrutura dos Arquivos JSON

### `filme.json`

```json
{
  "titulo": "Labirinto - A Magia do Tempo",
  "tituloOriginal": "Labyrinth",
  "ano": 1986,
  "duracao": 101,
  "diretor": "Jim Henson",
  "genero": "Fantasia e aventura",
  "sinopse": "Sarah é uma adolescente que precisa atravessar um misterioso labirinto para salvar seu irmão Toby, que foi levado por Jareth, o Rei dos Duendes. Durante sua jornada, ela enfrenta desafios, criaturas fantásticas e enigmas.",
  "curiosidades": [
    "O filme foi dirigido por Jim Henson.",
    "David Bowie interpreta Jareth, o Rei dos Duendes.",
    "George Lucas participou da produção como produtor executivo."
  ],
  "imagem": "assets/images/poster.jpg",
  "siteOficial": "https://www.henson.com/labyrinth/"
}
```
## `elenco.json`

```json
[
  {
    "nome": "Jennifer Connelly",
    "personagem": "Sarah",
    "imagem": "assets/images/jennifer_connelly.jpg",
    "descricao": "Jennifer Connelly interpreta Sarah, a protagonista que precisa atravessar o labirinto para salvar seu irmão.",
    "siteOficial": null
  },
  {
    "nome": "David Bowie",
    "personagem": "Jareth",
    "imagem": "assets/images/david_bowie.jpg",
    "descricao": "David Bowie interpreta Jareth, o Rei dos Duendes.",
    "siteOficial": "https://www.davidbowie.com/"
  },
  {
    "nome": "Toby Froud",
    "personagem": "Toby",
    "imagem": "assets/images/toby_froud.jpg",
    "descricao": "Toby Froud interpreta Toby, o irmão mais novo de Sarah.",
    "siteOficial": null
  }
]
]
```
