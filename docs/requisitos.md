# Requisitos de Software

Esta página reúne os requisitos levantados para o Verbo Solto: o que o sistema deve fazer (funcionais), como deve se comportar (não funcionais) e as regras do domínio.

## Requisitos funcionais

| ID | Requisito |
| :--- | :--- |
| **RF01** | Visualizar a plataforma sem cadastro. |
| **RF02** | Cadastro e autenticação de usuários. |
| **RF03** | Edição de perfil por usuário autenticado. |
| **RF04** | Publicação de obras (título, gênero e conteúdo). |
| **RF05** | Categorização de obras por gênero e até 5 tags. |
| **RF06** | Página de leitura otimizada. |
| **RF07** | Comentários em obras. |
| **RF08** | Curtidas e avaliações de obras. |
| **RF09** | Navegação com filtros (autor, gênero, tags, cidade, popularidade). |
| **RF10** | Perfil público de autores com estatísticas. |
| **RF11** | Seguir e deixar de seguir perfis de usuários. |
| **RF12** | Edição e exclusão de obras pelos autores. |
| **RF13** | Registro de leituras, curtidas e comentários. |

## Requisitos não funcionais

| ID | Requisito |
| :--- | :--- |
| **RNF01** | Disponibilidade de 99% semanal. |
| **RNF02** | Tempo de resposta inferior a 3 segundos em operações comuns (login, leitura de obras etc.). |
| **RNF03** | Interface responsiva para desktop e dispositivos móveis. |
| **RNF04** | Autenticação segura e criptografia de dados. |
| **RNF05** | Armazenamento de senhas com hash (BCrypt na especificação). |
| **RNF06** | Conformidade com padrões de acessibilidade (contraste, navegação por teclado). |
| **RNF07** | Suporte a múltiplos usuários simultâneos. |
| **RNF08** | Conteúdo de leitura pública disponível sem login. |

## Regras de negócio

| ID | Regra |
| :--- | :--- |
| **RN01** | Autores podem publicar quantas obras desejarem. |
| **RN02** | Autores podem editar ou excluir suas próprias obras a qualquer momento. |
| **RN03** | Comentários e avaliações são públicos e vinculados ao perfil do leitor. |
| **RN04** | A publicação exige título, gênero textual e conteúdo. |
| **RN05** | Máximo de 5 tags por obra. |

## Épicos e features

| Épico | Features |
| :--- | :--- |
| **1. Gerenciamento de Usuários** | **F1 – Cadastro e Autenticação:** cadastro, login, recuperação de senha.<br>**F2 – Perfil do Usuário:** edição e visualização de perfil; seguir perfis. |
| **2. Publicação e Gestão de Obras** | **F3 – Publicação de Obras:** criar, editar, excluir e salvar rascunhos; categorizar por tags e gêneros. |
| **3. Interação com Conteúdo** | **F4 – Estatísticas:** leituras, curtidas, comentários.<br>**F5 – Interação:** comentar e curtir obras.<br>**F6 – Feed:** obras em destaque e atividades. |
| **4. Navegação e Busca** | **F7 – Filtros Avançados:** autor, gênero, tags, cidade, popularidade. |

[:material-arrow-left: Anterior: Home](index.md){ .md-button }
[Próximo: Casos de Uso :material-arrow-right:](casos-de-uso.md){ .md-button .md-button--primary }
