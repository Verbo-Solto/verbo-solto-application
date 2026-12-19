# API REST

O backend expõe uma API REST em JSON. Em desenvolvimento, a URL base é `http://localhost:8000/api/`.

!!! info "Autenticação"
    Rotas marcadas com :material-lock: exigem o cabeçalho `Authorization: Bearer <access_token>`. O token é obtido em `POST /api/token/` ou devolvido no cadastro.

    As listagens são **paginadas** (10 itens por página). Use `?page=2` para avançar.

## Autenticação

| Método | Rota | Descrição |
| :--- | :--- | :--- |
| `POST` | `/api/register/` | Cria usuário e perfil. Recebe `username`, `email`, `password` e, opcionalmente, `full_name`, `bio` e `cidade`. Devolve `access` e `refresh`. |
| `POST` | `/api/token/` | Login. Devolve `access` e `refresh`. |
| `POST` | `/api/token/refresh/` | Renova o token de acesso a partir do `refresh`. |

??? example "Exemplo: cadastro"

    ```bash
    curl -X POST http://localhost:8000/api/register/ \
      -H "Content-Type: application/json" \
      -d '{"username": "maria", "email": "maria@exemplo.com", "password": "senha-forte", "cidade": "Quixadá"}'
    ```

    ```json
    {
      "message": "Usuário registrado com sucesso.",
      "access": "<token>",
      "refresh": "<token>"
    }
    ```

## Obras

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/obras/` | Público | Lista obras, com filtros, busca e ordenação. |
| `POST` | `/api/obras/` | :material-lock: | Cria obra; o autor é o usuário autenticado. |
| `GET` | `/api/obras/{id}/` | Público | Detalha uma obra. |
| `PUT` `PATCH` | `/api/obras/{id}/` | :material-lock: | Edita obra (apenas o autor). |
| `DELETE` | `/api/obras/{id}/` | :material-lock: | Exclui obra (apenas o autor). |
| `GET` | `/api/obras/minhas/` | :material-lock: | Obras do usuário, separadas em `publicadas` e `rascunhos`. |
| `GET` | `/api/obras/{id}/estatisticas/` | Público | `curtidas`, `visualizacoes`, `comentarios` e `avaliacao_media`. |
| `GET` | `/api/obras/estatisticas-gerais/` | Público | Totais da plataforma e número de escritores ativos. |
| `GET` | `/api/explorar/` | Público | Obras **publicadas**, com filtros, busca e ordenação. |

### Filtros, busca e ordenação

Valem para `/api/obras/` e `/api/explorar/`.

| Parâmetro | Exemplo | Efeito |
| :--- | :--- | :--- |
| `genero` | `?genero=poesia` | Filtra por gênero textual. |
| `tags__nome` | `?tags__nome=sertao` | Filtra por tag. |
| `autor__username` | `?autor__username=maria` | Filtra por autor. |
| `autor_cidade` | `?autor_cidade=Quixadá` | Filtra pela cidade do autor (apenas em `/api/explorar/`). |
| `search` | `?search=chuva` | Busca em título, conteúdo, tags e autor. |
| `ordering` | `?ordering=-curtidas` | Ordena por `publicada_em`, `curtidas`, `visualizacoes`, `comentarios`, `avaliacao_media` ou `titulo`. Use `-` para ordem decrescente. |

Esses parâmetros implementam o **RF09** (navegação com filtros por autor, gênero, tags, cidade e popularidade).

## Tags, coleções e capítulos

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `GET` `POST` | `/api/tags/` | Público | Lista e cria tags. |
| `GET` `PUT` `PATCH` `DELETE` | `/api/tags/{id}/` | Público | Consulta e altera uma tag. |
| `GET` `POST` | `/api/colecoes/` | :material-lock: | Coleções do usuário autenticado. |
| `GET` `PUT` `PATCH` `DELETE` | `/api/colecoes/{id}/` | :material-lock: | Gerencia uma coleção própria. |
| `GET` `POST` | `/api/capitulos/` | :material-lock: | Capítulos das obras do usuário autenticado. |
| `GET` `PUT` `PATCH` `DELETE` | `/api/capitulos/{id}/` | :material-lock: | Gerencia um capítulo. |
| `GET` | `/api/biblioteca/` | :material-lock: | Biblioteca do usuário, agrupada em `lendo`, `finalizados` e `favoritos`. |

!!! warning "Biblioteca em evolução"
    O endpoint `/api/biblioteca/` ainda é um protótipo: `lendo` devolve as obras publicadas do próprio usuário e `finalizados` e `favoritos` retornam listas vazias.

## Perfis e seguidores

| Método | Rota | Acesso | Descrição |
| :--- | :--- | :--- | :--- |
| `GET` `PUT` `PATCH` | `/api/profile/me/` | :material-lock: | Consulta e edita o perfil do usuário autenticado. |
| `GET` | `/api/profile/{username}/` | Público | Perfil público de um usuário. |
| `POST` | `/api/profile/{username}/seguir/` | :material-lock: | Passa a seguir o usuário. Retorna 400 ao tentar seguir a si mesmo. |
| `POST` | `/api/profile/{username}/deixar-de-seguir/` | :material-lock: | Deixa de seguir o usuário. |
| `GET` | `/api/profile/{username}/seguidores/` | :material-lock: | Lista os seguidores do usuário. |
| `GET` | `/api/profile/{username}/seguindo/` | :material-lock: | Lista quem o usuário segue. |

## Rastreabilidade com os requisitos

| Requisito | Endpoints |
| :--- | :--- |
| RF02, RF03 | `/api/register/`, `/api/token/`, `/api/profile/me/` |
| RF04, RF05, RF12 | `/api/obras/`, `/api/tags/` |
| RF06, RF01, RNF08 | `/api/obras/{id}/` (leitura pública) |
| RF09 | `/api/explorar/` e parâmetros de filtro |
| RF10 | `/api/profile/{username}/` |
| RF11 | `/api/profile/{username}/seguir/` e `/deixar-de-seguir/` |
| RF13 | `/api/obras/{id}/estatisticas/`, `/api/obras/estatisticas-gerais/` |

[:material-arrow-left: Anterior: Arquitetura e Tecnologias](arquitetura.md){ .md-button }
[Próximo: Como executar :material-arrow-right:](como-executar.md){ .md-button .md-button--primary }
