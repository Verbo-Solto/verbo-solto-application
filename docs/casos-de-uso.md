# Casos de Uso

## Visão geral

| ID | Caso de uso | Descrição | Ator |
| :--- | :--- | :--- | :--- |
| UC01 | Cadastrar Usuário | Novo usuário se registra na plataforma. | Usuário |
| UC02 | Editar Perfil | Usuário autenticado atualiza seus dados. | Leitor / Escritor |
| UC03 | Publicar Obra | Escritor publica nova obra. | Escritor |
| UC04 | Comentar Obra | Leitor comenta obra publicada. | Leitor |
| UC05 | Curtir e Avaliar Obra | Leitor curte e avalia obra. | Leitor |
| UC06 | Navegar com Filtros | Usuário filtra obras por critérios. | Qualquer usuário |
| UC07 | Seguir Perfil | Usuário segue outro perfil. | Usuário autenticado |
| UC08 | Editar/Excluir Obra | Escritor modifica ou remove obra. | Escritor |
| UC09 | Visualizar Perfil de Autor | Acesso ao perfil público de autor. | Leitor / Visitante |
| UC10 | Visualizar Obra | Acesso à página de leitura otimizada. | Leitor / Visitante |
| UC11 | Autenticar no Sistema | Login e logout de usuários. | Leitor / Escritor |
| UC12 | Exibir Estatísticas de Obra | Escritor visualiza métricas de engajamento. | Escritor |

```mermaid
graph LR
    V([Visitante]) --> UC06[UC06 Navegar com filtros]
    V --> UC09[UC09 Perfil de autor]
    V --> UC10[UC10 Visualizar obra]
    V --> UC01[UC01 Cadastrar]
    L([Leitor]) --> UC11[UC11 Login / Logout]
    L --> UC02[UC02 Editar perfil]
    L --> UC04[UC04 Comentar]
    L --> UC05[UC05 Curtir e avaliar]
    L --> UC07[UC07 Seguir perfil]
    E([Escritor]) --> UC03[UC03 Publicar obra]
    E --> UC08[UC08 Editar / excluir obra]
    E --> UC12[UC12 Estatísticas]
    E --> UC02
    E --> UC11
```

## Detalhamento

??? info "UC01 – Cadastrar Usuário"

    **Ator primário:** Usuário (Leitor/Escritor)
    **Pré-condições:** acesso à página de cadastro; usuário não autenticado.

    **Fluxo principal**

    1. Usuário seleciona "Cadastre-se".
    2. Sistema exibe formulário de cadastro.
    3. Usuário preenche dados obrigatórios e confirma.
    4. Sistema valida e registra o usuário.
    5. Sistema exibe mensagem de sucesso.

    **Fluxo alternativo:** 3a. Usuário cancela o cadastro e retorna à página inicial.
    **Exceção:** 4a. Dados inválidos ou faltando: "Preencha todos os campos obrigatórios".

??? info "UC02 – Editar Perfil"

    **Ator primário:** Usuário (Leitor/Escritor)
    **Pré-condições:** usuário autenticado.

    **Fluxo principal**

    1. Usuário acessa "Editar Perfil".
    2. Sistema exibe formulário com dados atuais.
    3. Usuário altera campos desejados.
    4. Usuário confirma a atualização.
    5. Sistema salva as alterações e exibe mensagem de sucesso.

    **Fluxo alternativo:** 3a. Usuário cancela; o sistema mantém os dados anteriores.
    **Exceção:** 4a. Dados inválidos: "Dados inválidos", retorna ao passo 2.

??? info "UC03 – Publicar Obra"

    **Ator primário:** Escritor
    **Pré-condições:** escritor autenticado e perfil completo.

    **Fluxo principal**

    1. Escritor acessa "Nova Obra".
    2. Sistema exibe formulário (título, gênero, conteúdo/anexo, tags).
    3. Escritor preenche os dados e confirma o envio.
    4. Sistema salva e publica a obra.

    **Fluxo alternativo:** 3a. Escritor salva como rascunho; o sistema registra sem publicar.
    **Exceção:** 2a. Campos obrigatórios vazios: "Preencha todos os campos obrigatórios", retorna ao passo 2.

??? info "UC04 – Comentar Obra"

    **Ator primário:** Leitor
    **Pré-condições:** leitor autenticado.

    **Fluxo principal**

    1. Leitor acessa a obra.
    2. Sistema exibe o campo de comentário.
    3. Leitor digita e envia o comentário.
    4. Sistema salva e exibe o comentário vinculado ao perfil do leitor.

    **Fluxo alternativo:** 3a. Leitor desiste e retorna à leitura sem salvar.
    **Exceção:** 3b. Comentário vazio ou inválido: "Comentário não pode estar vazio", retorna ao passo 2.

??? info "UC05 – Curtir e Avaliar Obra"

    **Ator primário:** Leitor
    **Pré-condições:** leitor autenticado.

    **Fluxo principal**

    1. Leitor acessa a obra.
    2. Sistema exibe as opções de curtir e avaliar.
    3. Leitor escolhe a avaliação e/ou curte.
    4. Sistema registra a ação e atualiza as métricas.

    **Fluxo alternativo:** 3a. Leitor remove a curtida ou altera a avaliação; o sistema atualiza as métricas.
    **Exceção:** não aplicável.

??? info "UC06 – Navegar com Filtros"

    **Ator primário:** Usuário (autenticado ou não)
    **Pré-condições:** acesso à página de navegação.

    **Fluxo principal**

    1. Usuário acessa a seção de obras.
    2. Sistema exibe os filtros disponíveis.
    3. Usuário aplica filtros.
    4. Sistema lista as obras conforme os critérios.

    **Fluxo alternativo:** 3a. Ajuste de filtros; o sistema atualiza a lista em tempo real.
    **Exceção:** 4a. Nenhum resultado: "Nenhuma obra encontrada com os critérios selecionados".

??? info "UC07 – Seguir Perfil"

    **Ator primário:** Usuário autenticado
    **Pré-condições:** usuário autenticado.

    **Fluxo principal**

    1. Usuário acessa o perfil de outro usuário.
    2. Sistema exibe o botão "Seguir".
    3. Usuário clica em "Seguir".
    4. Sistema registra o seguimento.

    **Fluxo alternativo:** 3a. Usuário clica em "Deixar de seguir"; o sistema remove o vínculo.
    **Exceção:** 3b. Tentativa de seguir o próprio perfil: "Você não pode seguir a si mesmo".

??? info "UC08 – Editar/Excluir Obra"

    **Ator primário:** Escritor (proprietário da obra)
    **Pré-condições:** escritor autenticado e dono da obra.

    **Fluxo principal**

    1. Escritor acessa a lista de obras.
    2. Sistema exibe as opções "Editar" e "Excluir".
    3. Escritor escolhe a ação.
    4. Se "Editar", o sistema exibe o formulário com os dados atuais e o escritor salva as alterações. Se "Excluir", o sistema pede confirmação e remove a obra.

    **Fluxo alternativo:** 4a. Escritor cancela; o sistema mantém o estado anterior.
    **Exceção:** 5a. Falha na operação: "Não foi possível concluir a ação. Tente novamente."

??? info "UC09 – Visualizar Perfil Público de Autor"

    **Ator primário:** Usuário (Leitor ou visitante)
    **Pré-condições:** nenhuma.

    **Fluxo principal**

    1. Usuário clica no nome de um autor.
    2. Sistema exibe biografia, obras e estatísticas de engajamento.

    **Exceção:** 2a. Perfil não encontrado: "Perfil não disponível".

??? info "UC10 – Visualizar Obra"

    **Ator primário:** Usuário (Leitor ou visitante)
    **Pré-condições:** obra publicada.

    **Fluxo principal**

    1. Usuário seleciona a obra.
    2. Sistema exibe o conteúdo com formatação de leitura (fonte, margens).

    **Exceção:** 2a. Obra indisponível ou removida: "Esta obra não está mais disponível".

??? info "UC11 – Autenticar no Sistema (Login/Logout)"

    **Ator primário:** Usuário (Leitor ou Escritor)
    **Pré-condições:** usuário cadastrado para login; autenticado para logout.

    **Fluxo principal (login)**

    1. Usuário acessa a tela de login.
    2. Informa e-mail e senha.
    3. Sistema valida e autentica.

    **Fluxo principal (logout):** o usuário clica em "Logout" e o sistema encerra a sessão.

    **Fluxo alternativo:** 3a. Esqueceu a senha; o sistema envia link de recuperação.
    **Exceção:** 3b. Dados inválidos: "Usuário ou senha incorretos".

??? info "UC12 – Exibir Estatísticas de Obra"

    **Ator primário:** Escritor
    **Pré-condições:** escritor autenticado.

    **Fluxo principal**

    1. Escritor acessa a página da obra.
    2. Sistema exibe leituras, curtidas e comentários.

    **Exceção:** 2a. Dados indisponíveis: "Estatísticas indisponíveis no momento".

[:material-arrow-left: Anterior: Requisitos de Software](requisitos.md){ .md-button }
[Próximo: Histórias de Usuário :material-arrow-right:](historias-de-usuario.md){ .md-button .md-button--primary }
