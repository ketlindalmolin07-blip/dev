# Backend de autenticacao

API simples para login com JWT usando Express + SQLite.

## Como rodar

1. Entre na pasta:

```bash
cd D:\sessionplus-backend
```

2. Instale dependencias:

```bash
npm install
```

3. Crie o arquivo `.env`:

```bash
copy .env.example .env
```

4. Inicie a API:

```bash
npm start
```

Backend padrao: `http://localhost:4000`.

## Criar logins sem terminal

Edite o arquivo `seed-users.json` e adicione seus usuarios:

```json
[
  { "login": "usuario1", "password": "123456" },
  { "login": "usuario2", "password": "123456" }
]
```

Depois reinicie o backend (`Ctrl + C` e `npm start`).
Ao iniciar, ele cria os logins novos e atualiza senha de login existente.

## Endpoints

- `GET /api/health`
- `POST /api/auth/register` com `{ "login": "usuario", "password": "senha" }`
- `POST /api/auth/login` com `{ "login": "usuario", "password": "senha" }`
- `GET /api/auth/me` com header `Authorization: Bearer <token>`
