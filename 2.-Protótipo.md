# Protótipo

O protótipo original do aplicativo foi idealizado com **três telas principais**. A navegação é feita com `Navigator.push`, de forma simples (sem envio de parâmetros entre telas).

## Telas do protótipo

1. **Tela Inicial** — apresentação do filme e acesso às outras duas telas.
2. **Tela Informações** — dados técnicos, enredo e curiosidades do filme, em uma única página com rolagem.
3. **Tela Elenco** — lista de atores, com foto, personagem, descrição e site oficial (quando houver).

## Fluxo de navegação do protótipo

```text
Tela Inicial
 ├── Informações do filme
 └── Elenco
```

## Finalidade de cada tela

### 1. Tela Inicial (`tela_inicial.dart`)
**Finalidade:** ponto de entrada do app. Mostra o pôster, o título, o título original e o ano do filme, além dos dois botões de navegação.

### 2. Tela Informações (`tela_informacoes.dart`)
**Finalidade:** apresentar, em uma única tela rolável (sem abas), os dados técnicos (ano, duração, diretor, gênero), o enredo e as curiosidades do filme, além de um botão para o site oficial.

### 3. Tela Elenco (`tela_elenco.dart`)
**Finalidade:** listar os atores cadastrados em `elenco.json`, mostrando foto, nome, personagem, descrição e, quando disponível, um botão para o site oficial do ator. Nesta versão do protótipo **não existe** uma tela de detalhes separada — todas as informações do ator ficam no próprio cartão da lista.

> A descrição detalhada de cada elemento visual (Widget e classe/atributo/método associado), assim como a estrutura dos JSONs usados por cada tela, está na página [Descrição dos elementos](03-Descricao-dos-elementos.md).

## Evolução do protótipo para a versão final

Depois de validado, o protótipo foi expandido para a versão final do aplicativo (5 telas), com as seguintes mudanças:

| O que mudou | Protótipo (3 telas) | Versão final (5 telas) |
|---|---|---|
| Telas | Inicial, Informações, Elenco | + Detalhes do Ator, + Equipe técnica |
| Tela Informações | Página única com rolagem | Reorganizada em 5 abas (`TabBar`/`TabBarView`) |
| Tela Elenco | `ListView.builder`, sem botão de detalhes | `Card` centralizado + botão "Ver detalhes" (navegação com parâmetro) |
| `filme.json` | Um único **objeto** | Uma **lista** com um objeto (`List<Filme>`) |
| Classe `Filme` | 10 atributos (sem histórico, produção, etc.) | Atributos ampliados: roteiro, história, produtores, figurino, maquiagem, fontes |
| Classe `Ator` | nome, personagem, imagem, descrição, siteOficial | + dataNascimento, localNascimento, biografia, curiosidade |
| Classe `Equipe` | não existia | criada, junto com `equipe.json` |
| `ServicoJson` | `carregarFilme()` (singular) + `carregarElenco()` | `carregarFilmes()` (lista) + `carregarElenco()` + `carregarEquipe()` |

Essa evolução (implementação completa, com as 5 telas) está documentada na página [Funcionalidades e implementações](04-Funcionalidades-e-Implementacoes.md).