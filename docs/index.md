# Verbo Solto

O **Verbo Solto** é uma plataforma web de publicação de obras literárias para **escritores independentes regionais**. O projeto nasceu para resolver uma dificuldade comum de autores locais: divulgar o próprio trabalho de forma **acessível e gratuita**, sem esbarrar nas barreiras dos sistemas comerciais de publicação.

O objetivo é dar visibilidade a esses autores e valorizar a cultura local e a produção literária cearense.

## Funcionalidades

<div class="grid-cards" markdown>

<div markdown>
### :material-account: Contas e perfis
Cadastro, login e edição de perfil de **Leitor** e **Escritor**, com perfil público e opção de seguir outros usuários.
</div>

<div markdown>
### :material-book-edit: Publicação de obras
Publicar, editar, excluir e salvar rascunhos, com categorização por gênero e até 5 tags.
</div>

<div markdown>
### :material-book-open-page-variant: Leitura otimizada
Página de leitura pensada para a web, aberta a qualquer visitante, sem exigir login.
</div>

<div markdown>
### :material-heart: Interação
Comentários, curtidas e avaliações de obras, vinculados ao perfil do leitor.
</div>

<div markdown>
### :material-magnify: Busca e filtros
Navegação por autor, gênero, tags, cidade e popularidade.
</div>

<div markdown>
### :material-chart-line: Estatísticas
Leituras, curtidas e comentários de cada obra, e perfil público de autores com métricas de engajamento.
</div>

</div>

## Escopo

=== "Dentro do escopo"

    - Cadastro, autenticação e edição de perfil de usuários (Leitor e Escritor).
    - Publicação, edição, exclusão e categorização de obras (título, gênero, tags).
    - Interface de leitura otimizada.
    - Comentários, curtidas e avaliações de obras.
    - Filtros de busca por autor, gênero, tags, cidade e popularidade.
    - Perfil público de autores com estatísticas de engajamento.

=== "Fora do escopo"

    - Formatos de publicação em áudio ou vídeo.
    - Monetização ou sistema de pagamento.

## Usuários

| Ator | O que faz |
| :--- | :--- |
| **Escritor** | Cadastra, publica, edita e exclui obras; acompanha estatísticas de engajamento. |
| **Leitor** | Navega pelas obras, comenta, curte e avalia publicações. |
| **Visitante** | Visualiza a plataforma e lê obras publicadas sem precisar de cadastro. |

## Tecnologias

| Camada | Tecnologia |
| :--- | :--- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS |
| Backend | Django e Django REST Framework |
| Autenticação | JWT (`djangorestframework-simplejwt`) e `django-allauth` |
| Banco de dados | SQLite |

Os detalhes estão em [Arquitetura e Tecnologias](arquitetura.md).

## Equipe

Projeto desenvolvido na disciplina de **Projeto Integrado em Engenharia de Software 2**, da Universidade Federal do Ceará, campus Quixadá.

- Vitor Loula Silva
- Paulo Vitor Pinheiro da Silva
- Pedro Henrique Santos Moreira
- Italo Kauã

[Próximo: Requisitos de Software :material-arrow-right:](requisitos.md){ .md-button .md-button--primary }
