# Loja API

API de uma loja construída com NestJS e TypeScript.

## Tecnologias utilizadas

- Node.js
- NestJS
- TypeScript
- TypeORM
- PostgreSQL
- Redis
- Docker Compose
- dotenv
- bcrypt

## O que a aplicação faz

Esta API gerencia recursos de loja, incluindo:

- usuários
- produtos
- pedidos
- autenticação JWT
- cache com Redis

## Organização das pastas

- `src/`
  - `app.module.ts` - módulo raiz da aplicação
  - `main.ts` - bootstrap da aplicação
  - `config/` - configuração do PostgreSQL e do ambiente
  - `db/` - configuração de banco de dados e migrações
  - `modulos/`
    - `autenticacao/` - login, guardas e serviço de autenticação
    - `pedido/` - entidades, controller e serviço de pedidos
    - `produto/` - entidades, controller e serviço de produtos
    - `usuario/` - entidades, controller e serviço de usuários
  - `recursos/`
    - `filtros/` - filtro global de exceções
    - `interceptores/` - interceptadores como logger
    - `pipes/` - pipes para transformação e validação, como hash de senha
- `test/` - configuração de testes end-to-end

## Requisitos

- Node.js
- npm
- Docker
- Docker Compose

## Como rodar localmente

1. Copie ou crie um arquivo `.env` na raiz do projeto com as variáveis:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_USERNAME=root
DB_PASSWORD=root
DB_NAME=db_loja
DB_ADMIN_EMAIL=admin@root.com
```

2. Suba os serviços Docker:

```bash
docker compose up -d
```

3. Instale dependências:

```bash
npm install
```

4. Inicie em modo de desenvolvimento:

```bash
npm run start:dev
```

## Comandos úteis

- `npm run build` - compilar o projeto
- `npm run start` - iniciar a aplicação em modo normal
- `npm run start:dev` - iniciar com watch
- `npm run test` - executar testes unitários
- `npm run test:e2e` - rodar testes end-to-end
- `npm run lint` - rodar lint

## Observações

- O servidor Nest roda na porta `3000` por padrão.
- O PostgreSQL usa a configuração do `docker-compose.yaml` e as variáveis do `.env`.
- Se a porta `3000` estiver ocupada, libere-a ou altere em `src/main.ts`.
