# Arquitetura e Tecnologias

O Verbo Solto é uma aplicação web dividida em duas partes independentes que se comunicam por uma **API REST** em JSON: um **backend** em Django e um **frontend** em Next.js.

```mermaid
graph LR
    U([Navegador]) -->|HTTP| F[Frontend<br/>Next.js :3000]
    F -->|REST + JWT| B[Backend<br/>Django REST Framework :8000]
    B --> D[(SQLite<br/>db.sqlite3)]
```

## Backend

O backend é um projeto Django chamado `allauth_vs`, com dois apps de domínio:

| App | Responsabilidade |
| :--- | :--- |
| `allauth_vs` | Configurações, roteamento principal, cadastro (`/api/register/`) e emissão de tokens JWT. |
| `profile_vs` | Perfil do usuário (bio, cidade, imagem) e relações de seguir/seguido. |
| `obras_vs` | Obras, tags, coleções e capítulos, além de busca, filtros e estatísticas. |

```mermaid
graph TB
    subgraph Django
        R[urls.py]
        R --> A[allauth_vs<br/>registro e token]
        R --> P[profile_vs<br/>perfis e seguidores]
        R --> O[obras_vs<br/>obras, tags, coleções, capítulos]
    end
    A --> JWT[SimpleJWT]
    P --> DB[(SQLite)]
    O --> DB
    A --> DB
```

### Autenticação

- A autenticação da API usa **JWT** (`djangorestframework-simplejwt`), enviado no cabeçalho `Authorization: Bearer <token>`.
- O token de acesso dura **60 minutos** e o de renovação dura **1 dia**.
- As senhas são armazenadas com o hash padrão do Django, nunca em texto puro.
- O cadastro cria o `User` e o `UserProfile` e já devolve os tokens, então o usuário entra logado.

### Permissões

| Recurso | Leitura | Escrita |
| :--- | :--- | :--- |
| Obras | Pública | Autenticado; só o autor altera a própria obra. |
| Tags | Pública | Pública |
| Coleções e capítulos | Autenticado, apenas os do próprio usuário | Autenticado |
| Perfil público | Pública | Não se aplica |
| Perfil próprio, seguir, listas de seguidores | Autenticado | Autenticado |

Essas regras sustentam o **RNF08**: o conteúdo publicado pode ser lido sem login.

### Modelo de dados

```mermaid
erDiagram
    USER ||--|| USERPROFILE : possui
    USER ||--o{ OBRA : escreve
    USER ||--o{ COLECAO : cria
    COLECAO ||--o{ OBRA : agrupa
    OBRA ||--o{ CAPITULO : contem
    OBRA }o--o{ TAG : "classificada por"
    USERPROFILE }o--o{ USERPROFILE : segue

    USERPROFILE {
        text bio
        string cidade
        binary imagem
    }
    OBRA {
        string titulo
        slug slug
        text conteudo
        text rascunho
        string genero
        string status "publicada ou rascunho"
        string resumo
        string cidade
        binary capa
        int curtidas
        int visualizacoes
        int comentarios
        float avaliacao_media
        datetime publicada_em
    }
    CAPITULO {
        string titulo
        text descricao
        int ordem
        json paginas
    }
    COLECAO {
        string nome
        text descricao
    }
    TAG {
        string nome
    }
```

Pontos importantes do modelo:

- **`Obra.status`** controla o ciclo de vida: `rascunho` (visível só ao autor) e `publicada` (visível a todos). Os endpoints públicos de exploração e estatísticas gerais consideram apenas obras publicadas.
- **`Obra.slug`** é gerado a partir do título e garantido como único (`titulo`, `titulo-1`, `titulo-2`...).
- **Imagens** (capa da obra e foto do perfil) ficam no próprio banco, em campos binários.
- **Capítulos** guardam suas páginas como uma lista JSON de HTML/texto.
- **Seguir** é um relacionamento muitos-para-muitos do perfil consigo mesmo.
- Curtidas, visualizações, comentários e avaliação média são **contadores** guardados na própria obra.

## Frontend

O frontend é uma aplicação **Next.js** (App Router) escrita em **TypeScript**, com **Tailwind CSS** e componentes de interface compartilhados. O editor de texto das obras usa **Tiptap**.

| Pasta | Conteúdo |
| :--- | :--- |
| `app/` | Rotas da aplicação (uma pasta por página). |
| `components/` | Componentes de tela, como `leitor-obra`, `interface-escrita`, `filtros-exploracao` e `modal-autenticacao`. |
| `components/ui/` | Componentes base de interface. |
| `hooks/`, `lib/`, `types/` | Hooks, utilitários e tipos TypeScript. |

Rotas protegidas usam o componente `ProtectedRoute`, que exige usuário autenticado.

## Tecnologias

| Camada | Tecnologia | Uso |
| :--- | :--- | :--- |
| Frontend | Next.js, React, TypeScript | Interface e roteamento |
| Frontend | Tailwind CSS | Estilização responsiva (RNF03) |
| Frontend | Tiptap | Editor de texto rico para escrever obras |
| Backend | Django | Framework web e ORM |
| Backend | Django REST Framework | API REST, serializers e paginação |
| Backend | django-filter | Filtros por gênero, tag, autor e cidade |
| Backend | SimpleJWT | Autenticação por token |
| Backend | django-allauth | Contas de usuário |
| Backend | django-cors-headers | Liberação de CORS para o frontend |
| Backend | Pillow | Manipulação de imagens |
| Banco de dados | SQLite | Persistência em desenvolvimento |

[:material-arrow-left: Anterior: Histórias de Usuário](historias-de-usuario.md){ .md-button }
[Próximo: API REST :material-arrow-right:](api.md){ .md-button .md-button--primary }
