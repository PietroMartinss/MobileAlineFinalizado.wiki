# Wiki — Labirinto: A Magia do Tempo

## 1. Dados do filme

### 1.1 Identificação

**Título:** Labirinto: A Magia do Tempo  
**Título original:** Labyrinth  
**Ano de lançamento:** 1986  
**Duração:** 101 minutos  
**Direção:** Jim Henson  
**Roteiro:** Terry Jones  
**Gênero:** Fantasia e aventura  

### 1.2 Enredo

O filme acompanha Sarah, uma adolescente que precisa entrar em um mundo fantástico para salvar seu irmão mais novo, Toby. O bebê é levado por Jareth, o Rei dos Duendes, e Sarah recebe um período limitado para atravessar um enorme labirinto e chegar ao castelo onde seu irmão está.

Durante sua jornada, Sarah encontra diferentes criaturas e personagens, enfrenta desafios e precisa resolver os enigmas do labirinto para continuar avançando.

A história combina elementos de fantasia, aventura, criaturas fantásticas e situações que fazem a protagonista amadurecer durante sua jornada.

### 1.3 Dados técnicos

- **Título:** Labirinto: A Magia do Tempo
- **Título original:** Labyrinth
- **Ano:** 1986
- **Duração:** 101 minutos
- **Direção:** Jim Henson
- **Roteiro:** Terry Jones
- **História:** Dennis Lee e Jim Henson
- **Produção:** Eric Rattray
- **Produção executiva:** George Lucas e David Lazer
- **Fotografia:** Alex Thomson
- **Edição:** John Grover
- **Direção de elenco:** Jane Jenkins
- **Designer de produção:** Elliot Scott
- **Figurinos:** Ellis Flyte, Brian Froud e Polly Smith
- **Composição musical:** Trevor Jones
- **Maquiagem:** Nick Dudman, Derry Haws e Wally Schneiderman

### 1.4 Elenco principal

#### David Bowie — Jareth

David Bowie interpreta Jareth, o Rei dos Duendes, responsável por levar Toby para seu reino.

#### Jennifer Connelly — Sarah

Jennifer Connelly interpreta Sarah, protagonista da história, que atravessa o labirinto para resgatar seu irmão.

#### Toby Froud — Toby

Toby Froud interpreta Toby, o bebê que é levado para o reino dos Duendes.

#### Shelley Thompson — Madrasta de Sarah

Shelley Thompson interpreta a madrasta de Sarah.

#### Christopher Malcolm — Pai de Sarah

Christopher Malcolm interpreta o pai de Sarah.

#### Shari Weiser — Hoggle

Shari Weiser participa da interpretação física de Hoggle.

#### Brian Henson — Hoggle / Goblin

Brian Henson participa da manipulação e interpretação de personagens e criaturas do filme.

#### Ron Mueck — Ludo / Firey

Ron Mueck participa da interpretação e manipulação de criaturas do filme.

#### Rob Mills — Ludo / Firey

Rob Mills participa da interpretação de personagens e criaturas.

#### Dave Goelz — Didymus e outras criaturas

Dave Goelz participa da interpretação e voz de diversos personagens e criaturas.

#### Frank Oz — The Wiseman

Frank Oz interpreta e dá voz ao The Wiseman.

### 1.5 Curiosidades

- Jim Henson, conhecido principalmente por seu trabalho com os Muppets, dirigiu o filme.
- David Bowie interpreta Jareth e também participa da trilha sonora.
- George Lucas participou como produtor executivo.
- Brian Froud participou do desenvolvimento visual e dos figurinos do filme.
- O filme utiliza diversas técnicas de manipulação de marionetes, fantasias e criaturas.
- David Bowie escreveu e interpretou músicas utilizadas no filme, incluindo "Magic Dance".

### 1.6 Pôster do filme

(imagem)

---

# 2. Protótipo

O protótipo apresenta a estrutura das telas do aplicativo e a forma como o usuário navega entre elas.

O aplicativo possui cinco telas principais:

1. Tela Inicial
2. Tela de Informações
3. Tela de Elenco
4. Tela de Detalhes do Ator
5. Tela de Equipe

## 2.1 Tela Inicial

(imagem)

A tela inicial apresenta o filme e disponibiliza os principais caminhos de navegação do aplicativo.

A partir dela, o usuário pode acessar:

- Informações do filme;
- Elenco;
- Equipe;
- Site oficial relacionado à obra.

## 2.2 Tela de Informações

(imagem)

A tela de informações apresenta o conteúdo do filme separado em abas:

- Enredo;
- Dados técnicos;
- História;
- Produção;
- Curiosidades.

A divisão em abas permite organizar uma quantidade maior de informações sem deixar a tela visualmente sobrecarregada.

## 2.3 Tela de Elenco

(imagem)

A tela de elenco apresenta uma lista dos participantes do filme.

Cada item apresenta:

- Foto;
- Nome;
- Personagem;
- Descrição resumida.

Ao selecionar um participante, o aplicativo abre a tela de detalhes utilizando o participante selecionado como parâmetro.

## 2.4 Tela de Detalhes do Ator

(imagem)

A tela de detalhes apresenta informações mais completas sobre o participante selecionado.

São apresentados:

- Imagem;
- Nome;
- Personagem;
- Participação no filme;
- Data de nascimento, quando disponível;
- Local de nascimento, quando disponível;
- Biografia;
- Curiosidade;
- Site oficial, quando disponível.

Essa tela utiliza os dados do objeto `Ator` recebido pela navegação.

## 2.5 Tela de Equipe

(imagem)

A tela de equipe apresenta os profissionais envolvidos na produção do filme.

São apresentadas informações como:

- Nome;
- Função;
- Descrição;
- Participação na produção.

---

# 3. Descrição dos elementos

## 3.1 Tela Inicial

A tela inicial possui:

- Imagem do pôster do filme;
- Título;
- Texto introdutório;
- Botão para acessar as informações;
- Botão para acessar o elenco;
- Botão para acessar a equipe;
- Botão para acessar o site oficial.

A organização dos elementos é centralizada para manter uma aparência semelhante à de uma aplicação para dispositivos móveis.

## 3.2 Tela de Informações

A tela possui:

- Título da tela;
- Abas de navegação;
- Conteúdo correspondente à aba selecionada;
- Botão de retorno.

As informações apresentadas são obtidas a partir do objeto `Filme`.

## 3.3 Tela de Elenco

Cada item da lista possui:

- Imagem do participante;
- Nome;
- Nome do personagem;
- Descrição resumida;
- Área selecionável para abrir os detalhes.

Os elementos são gerados a partir da lista de objetos `Ator`.

## 3.4 Tela de Detalhes do Ator

A tela possui:

- Imagem do participante;
- Nome;
- Personagem;
- Descrição;
- Data de nascimento;
- Local de nascimento;
- Biografia;
- Curiosidade;
- Botão para o site oficial, quando disponível.

Os textos maiores ficam somente nessa tela, enquanto a tela de elenco apresenta uma descrição mais curta.

## 3.5 Tela de Equipe

A tela apresenta uma lista dos profissionais da produção.

Cada item apresenta:

- Nome;
- Função;
- Descrição;
- Informações relacionadas à participação na produção.

---

# 4. Finalidade de cada tela

## 4.1 Tela Inicial

A finalidade da tela inicial é servir como ponto de entrada do aplicativo e permitir que o usuário escolha qual conteúdo deseja consultar.

## 4.2 Tela de Informações

A finalidade da tela de informações é apresentar os principais dados do filme de maneira organizada.

As abas permitem separar o conteúdo em diferentes categorias:

- Enredo;
- Dados técnicos;
- História;
- Produção;
- Curiosidades.

## 4.3 Tela de Elenco

A finalidade da tela de elenco é apresentar os participantes do filme de forma resumida e permitir que o usuário selecione uma pessoa para visualizar informações adicionais.

## 4.4 Tela de Detalhes do Ator

A finalidade da tela de detalhes é apresentar informações completas sobre o participante selecionado.

Essa tela também demonstra a navegação com parâmetros, pois recebe um objeto `Ator` da tela anterior.

## 4.5 Tela de Equipe

A finalidade da tela de equipe é apresentar os profissionais envolvidos na produção do filme e suas respectivas funções.

---

# 5. Widgets de cada elemento

## 5.1 Tela Inicial

| Elemento | Widget utilizado |
|---|---|
| Estrutura principal | `Scaffold` |
| Conteúdo vertical | `SingleChildScrollView` |
| Organização | `Column` |
| Centralização | `Center` |
| Limitação da largura | `SizedBox` |
| Pôster | `Image.asset` |
| Título | `Text` |
| Botões | `ElevatedButton` |
| Espaçamento | `SizedBox` |

## 5.2 Tela de Informações

| Elemento | Widget utilizado |
|---|---|
| Estrutura | `Scaffold` |
| Abas | `TabBar` |
| Conteúdo das abas | `TabBarView` |
| Controle das abas | `DefaultTabController` |
| Texto | `Text` |
| Organização | `Column` |
| Rolagem | `SingleChildScrollView` |
| Centralização | `Center` |
| Largura da tela | `SizedBox` |

## 5.3 Tela de Elenco

| Elemento | Widget utilizado |
|---|---|
| Estrutura | `Scaffold` |
| Lista | `ListView.builder` |
| Item | `Card` |
| Imagem | `Image.asset` |
| Nome | `Text` |
| Personagem | `Text` |
| Descrição | `Text` |
| Área clicável | `InkWell` |
| Organização do item | `Row` e `Column` |

## 5.4 Tela de Detalhes do Ator

| Elemento | Widget utilizado |
|---|---|
| Estrutura | `Scaffold` |
| Rolagem | `SingleChildScrollView` |
| Organização | `Column` |
| Imagem | `Image.asset` |
| Nome | `Text` |
| Personagem | `Text` |
| Informações | `Text` |
| Seções | `Card` |
| Site oficial | `ElevatedButton` |
| Centralização | `Center` |
| Largura | `SizedBox` |

## 5.5 Tela de Equipe

| Elemento | Widget utilizado |
|---|---|
| Estrutura | `Scaffold` |
| Lista | `ListView.builder` |
| Item | `Card` |
| Nome | `Text` |
| Função | `Text` |
| Descrição | `Text` |
| Organização | `Column` |

---

# 6. Classes, atributos e métodos

O aplicativo utiliza programação orientada a objetos para representar os dados apresentados nas telas.

## 6.1 Classe Filme

Arquivo:

`lib/modelos/filme.dart`

A classe `Filme` representa as informações do filme.

### Principais atributos

- `titulo`
- `original`
- `ano`
- `duracao`
- `diretor`
- `genero`
- `sinopse`
- `roteiro`
- `historia`
- `produtores`
- `produtoresExecutivos`
- `fotografia`
- `editor`
- `casting`
- `designerProducao`
- `figurinos`
- `compositor`
- `maquiagem`
- `curiosidades`

### Método

`Filme.fromJson()`

Esse método transforma um objeto JSON em uma instância da classe `Filme`.

---

## 6.2 Classe Ator

Arquivo:

`lib/modelos/ator.dart`

A classe `Ator` representa cada participante do elenco.

### Atributos

- `nome`
- `personagem`
- `imagem`
- `descricao`
- `dataNascimento`
- `localNascimento`
- `biografia`
- `curiosidade`
- `siteOficial`

### Métodos

`Ator.fromJson()`

Converte os dados de um objeto JSON em um objeto da classe `Ator`.

`possuiSiteOficial()`

Verifica se o participante possui um endereço de site oficial cadastrado.

---

## 6.3 Classe Equipe

Arquivo:

`lib/modelos/equipe.dart`

A classe `Equipe` representa os profissionais envolvidos na produção.

### Atributos

- `nome`
- `funcao`
- `descricao`
- `imagem`

### Método

`Equipe.fromJson()`

Converte os dados provenientes do JSON em um objeto da classe `Equipe`.

---

## 6.4 Serviço de carregamento dos JSONs

Arquivo:

`lib/servicos/servico_json.dart`

O `ServicoJson` é responsável por carregar os arquivos JSON presentes na pasta de assets e transformar seus dados em listas de objetos.

São carregados:

- `filme.json`
- `elenco.json`
- `equipe.json`

As informações não são inseridas diretamente nas telas como textos fixos. Elas são carregadas dos arquivos JSON e transformadas em objetos.

---

## 6.5 Navegação

A navegação entre telas utiliza o `Navigator`.

A navegação simples utiliza:

`Navigator.push()`

Para abrir telas como:

- Informações;
- Elenco;
- Equipe.

Na tela de elenco existe uma navegação com parâmetro.

Ao selecionar um ator, o objeto correspondente é enviado para:

`TelaDetalhesAtor`

A tela recebe:

`Ator ator`

Dessa forma, o aplicativo consegue apresentar os detalhes do participante que foi selecionado.

---

## 6.6 Navegação externa

Para acessar sites externos, o aplicativo utiliza o pacote:

`url_launcher`

O endereço cadastrado no atributo `siteOficial` é utilizado para abrir o site correspondente no navegador.

---

# 7. Explicação das funcionalidades

## 7.1 Visualização das informações do filme

O usuário pode consultar as informações principais do filme através da tela de informações.

O conteúdo é separado em categorias para facilitar a leitura.

## 7.2 Visualização do elenco

O aplicativo apresenta os participantes em uma lista.

A lista é criada a partir dos objetos carregados do arquivo `elenco.json`.

## 7.3 Visualização de detalhes

Ao tocar em um participante, o aplicativo abre a tela de detalhes.

O objeto correspondente é enviado para a nova tela.

Dessa forma, a tela de detalhes não precisa procurar novamente qual participante foi selecionado.

## 7.4 Visualização da equipe

A tela de equipe apresenta os profissionais responsáveis por diferentes funções na produção.

## 7.5 Acesso a sites externos

Quando existe um site oficial cadastrado, o aplicativo disponibiliza um botão para acessá-lo.

O navegador do dispositivo é utilizado para abrir o endereço.

## 7.6 Rolagem das telas

As telas que apresentam maior quantidade de informações utilizam elementos de rolagem para que todo o conteúdo possa ser visualizado em uma tela com dimensões reduzidas.

## 7.7 Organização para visualização em celular

O conteúdo das telas utiliza uma largura limitada e centralizada para reproduzir uma apresentação semelhante à de um dispositivo móvel mesmo quando o aplicativo é executado em um navegador.

---

# 8. Explicação da implementação

## 8.1 Organização dos arquivos

O projeto foi organizado separando modelos, serviços e telas.

### Modelos

A pasta `modelos` contém as classes responsáveis por representar os dados:

- `filme.dart`
- `ator.dart`
- `equipe.dart`

### Serviços

A pasta `servicos` contém o carregamento dos dados:

- `servico_json.dart`

### Telas

A pasta `telas` contém as interfaces:

- `tela_inicial.dart`
- `tela_informacoes.dart`
- `tela_elenco.dart`
- `tela_detalhes_ator.dart`
- `tela_equipe.dart`

### Dados

Os arquivos JSON ficam em:

`assets/data/`

São utilizados:

- `filme.json`
- `elenco.json`
- `equipe.json`

### Imagens

As imagens ficam em:

`assets/images/`

O `pubspec.yaml` declara as pastas de dados e imagens como assets do aplicativo.

---

## 8.2 Implementação dos dados

Os dados são armazenados em arquivos JSON.

O serviço responsável pelo carregamento lê esses arquivos utilizando os recursos de assets do Flutter.

Depois da leitura, os dados são convertidos em objetos utilizando os métodos `fromJson()` das classes.

Assim, o fluxo dos dados funciona da seguinte forma:

JSON → objetos → listas → telas

Isso permite que o conteúdo apresentado pelo aplicativo seja separado da estrutura visual das telas.

---

## 8.3 Implementação da lista de elenco

O arquivo `elenco.json` contém uma lista de participantes.

Cada participante possui informações como:

- Nome;
- Personagem;
- Imagem;
- Descrição;
- Data de nascimento;
- Local de nascimento;
- Biografia;
- Curiosidade;
- Site oficial.

O serviço transforma cada elemento do JSON em um objeto `Ator`.

A tela de elenco utiliza essa lista para construir os cards utilizando `ListView.builder`.

---

## 8.4 Implementação da navegação com parâmetros

Quando o usuário seleciona um ator, o aplicativo utiliza o objeto correspondente para abrir a tela de detalhes.

A tela de detalhes recebe esse objeto através do construtor.

Assim, por exemplo, ao selecionar Jennifer Connelly, a tela de detalhes recebe o objeto que contém todas as informações dela.

A mesma tela pode ser utilizada para qualquer participante do elenco.

Isso evita a necessidade de criar uma tela diferente para cada ator.

---

## 8.5 Implementação dos sites oficiais

Os endereços dos sites oficiais são armazenados nos dados do participante.

Quando existe um endereço, o aplicativo apresenta um botão para acessá-lo.

O pacote `url_launcher` é utilizado para realizar a abertura do endereço no navegador.

---

## 8.6 Implementação das imagens

As imagens utilizadas pelo aplicativo são armazenadas na pasta:

`assets/images/`

Os caminhos das imagens também são associados aos objetos do JSON.

Dessa maneira, o objeto `Ator` possui o caminho da imagem correspondente ao participante.

---

## 8.7 Implementação da interface

As telas foram desenvolvidas utilizando widgets do Flutter.

Foi utilizada uma estrutura baseada em `Scaffold`, com organização dos conteúdos através de `Column`, `Row`, `Card`, `Text`, `Image.asset`, `ListView.builder`, `SingleChildScrollView` e outros widgets.

As telas com grande quantidade de informações possuem rolagem.

A largura do conteúdo também foi limitada e centralizada para proporcionar uma visualização semelhante à de um celular.

---

# 9. Print de cada tela

## 9.1 Tela Inicial

(imagem)

**Descrição:** tela inicial do aplicativo, responsável por apresentar o filme e os caminhos principais de navegação.

## 9.2 Tela de Informações

(imagem)

**Descrição:** tela que apresenta o conteúdo do filme dividido nas abas Enredo, Dados técnicos, História, Produção e Curiosidades.

## 9.3 Tela de Elenco

(imagem)

**Descrição:** tela que apresenta a lista de participantes do filme com informações resumidas.

## 9.4 Tela de Detalhes do Ator

(imagem)

**Descrição:** tela que apresenta as informações completas do participante selecionado.

## 9.5 Tela de Equipe

(imagem)

**Descrição:** tela que apresenta os profissionais envolvidos na produção do filme.

---

# 10. Vídeo da navegação completa

(imagem)

**Vídeo da navegação completa do aplicativo.**

O vídeo demonstra a utilização das principais funcionalidades do aplicativo, incluindo:

1. Abertura da tela inicial;
2. Acesso à tela de informações;
3. Navegação entre as abas;
4. Retorno para a tela inicial;
5. Acesso ao elenco;
6. Seleção de um participante;
7. Abertura da tela de detalhes;
8. Visualização das informações detalhadas;
9. Acesso ao site oficial, quando disponível;
10. Retorno ao aplicativo;
11. Acesso à equipe;
12. Navegação entre as telas.

---

# 11. Referências

## Informações sobre o filme

**The Jim Henson Company.** Informações oficiais relacionadas a *Labyrinth*.

**IMDb.** *Labyrinth* — informações, créditos e elenco.

**Sony Pictures.** Informações relacionadas ao filme *Labyrinth*.

## Informações sobre David Bowie

**David Bowie Official Website.** Site oficial do artista.

## Informações sobre produção e créditos

**IMDb.** Créditos completos de *Labyrinth*.

**The Jim Henson Company.** Informações sobre Jim Henson e produções relacionadas ao filme.

## Tecnologias utilizadas

**Flutter.** Framework utilizado para desenvolvimento do aplicativo.

**Dart.** Linguagem de programação utilizada no projeto.

**url_launcher.** Pacote utilizado para abertura de endereços externos.

---

# Conclusão

O aplicativo foi desenvolvido para reunir e organizar as principais informações do filme *Labirinto: A Magia do Tempo* em uma aplicação Flutter orientada a objetos.

O projeto utiliza classes para representar os dados, arquivos JSON para armazenar as informações e listas de objetos para alimentar as telas.

Além da apresentação das informações do filme, o aplicativo possui navegação entre diferentes telas, navegação com passagem de parâmetros, apresentação de listas, utilização de imagens e acesso a sites externos.

A estrutura também separa os dados da interface, permitindo que as informações sejam carregadas dos arquivos JSON e utilizadas pelos objetos correspondentes.