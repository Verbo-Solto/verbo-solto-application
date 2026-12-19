# Como executar

O Verbo Solto roda em dois processos ao mesmo tempo, o backend e o frontend. Use um terminal para cada um.

!!! note "Pré-requisitos"
    - Python 3.10 ou superior
    - Node.js 18 ou superior e npm

Clone o repositório:

```bash
git clone https://github.com/Verbo-Solto/verbo-solto-application.git
cd verbo-solto-application
```

## 1. Backend (Django), porta 8000

=== "Windows (PowerShell)"

    ```powershell
    cd back
    python -m venv venv
    .\venv\Scripts\Activate.ps1
    pip install -r requirements.txt
    python manage.py migrate
    python manage.py runserver
    ```

=== "Linux / macOS"

    ```bash
    cd back
    python3 -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
    python manage.py migrate
    python manage.py runserver
    ```

O backend fica disponível em <http://localhost:8000>. Para acessar o painel administrativo em `/admin/`, crie um superusuário:

```bash
python manage.py createsuperuser
```

## 2. Frontend (Next.js), porta 3000

Em outro terminal:

```bash
cd front/front-new
npm install
npm run dev
```

O frontend fica disponível em <http://localhost:3000>. Ele consome a API em `localhost:8000`, então o backend precisa estar rodando.

## Executar esta documentação localmente

```bash
pip install -r requirements-docs.txt
mkdocs serve
```

O site abre em <http://localhost:8000> por padrão. Se o backend estiver rodando, use outra porta: `mkdocs serve -a localhost:8001`.

## Publicar a documentação

A documentação é publicada no GitHub Pages por um workflow do GitHub Actions (`.github/workflows/docs.yml`), a cada alteração em `docs/` ou em `mkdocs.yml` na branch `main`.

Na primeira vez, ative o Pages no repositório: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

[:material-arrow-left: Anterior: API REST](api.md){ .md-button }
