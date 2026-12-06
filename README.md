<<<<<<< HEAD
# Sistema de Usuários - Flask MVC

Projeto web feito em Python com Flask usando a arquitetura MVC, com cadastro, login, perfil de usuário e painel administrativo.

## Tecnologias

- Python e Flask
- Flask-SQLAlchemy
- MySQL (PyMySQL)
- python-dotenv
- HTML, CSS e Jinja2

## Como rodar

1. Crie o banco de dados `meu_banco_flask` no MySQL (ou execute o arquivo `schema.sql` no MySQL Workbench).

2. Crie e ative o ambiente virtual:

```bash
python -m venv venv
# Windows:
.\venv\Scripts\Activate.ps1
# Linux / macOS:
source venv/bin/activate
```

3. Instale as dependências:

```bash
pip install -r requirements.txt
```

4. Crie um arquivo `.env` na raiz do projeto com as configurações do banco:

```env
SECRET_KEY=sua_chave_secreta
DATABASE_URL=mysql+pymysql://USUARIO:SENHA@localhost:3306/meu_banco_flask
```

5. Execute o projeto:

```bash
python run.py
```

Depois é só acessar `http://127.0.0.1:5000` no navegador.

## Rotas principais

- `/` - Página inicial
- `/cadastro` - Cadastro de novo usuário
- `/login` - Login
- `/logout` - Sair da conta
- `/perfil` - Dados do usuário logado
- `/admin/usuarios` - Lista de usuários cadastrados (apenas admin)

## Logins de teste (`schema.sql`)

- **Admin:** `admin@email.com` / `admin123`
- **Comum:** `marlon@email.com` / `senha123`

=======
# Flask_backend
>>>>>>> 0955060d39d3bf224151cb3cad121ce62b5ee2f8
