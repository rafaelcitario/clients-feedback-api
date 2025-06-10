# Feedback de clientes

![Version](https://img.shields.io/badge/version-v0.0.0-green)
![Nest.js](https://img.shields.io/badge/Node.js-v11.0.1+-green)
![Node.js](https://img.shields.io/badge/Node.js-v22.15.1+-green)
![TypeScript](https://img.shields.io/badge/TypeScript-v5.8.3+-green)
![Prisma](https://img.shields.io/badge/Prisma_ORM-v6.9.0-green)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-green)

## **Sistema de Feedback de Clientes**

* CRUD de feedback com nota e comentário
* Admin responde e visualiza por produto
* Simulação de envio de e-mail para o cliente
* **🧭 Ramo:** E-commerce, SaaS, B2B

### Modelagem do banco (conceitual)

serão adicionados os campos createdAt, updatedAt, active e etc...

![alt text](image.png)

## 📦 Instalação

1. Clone o repositório:

```bash
git clone https://github.com/rafaelcitario/feedback-client-api.git
```

2. Instale as dependências:

```bash
npm install
```

3. Subir container docker com postgreSQL:

```bash
npx docker compose up -d
```

4. Configure o banco de dados:

```bash
npx prisma migrate dev
```

5. Configure as variáveis de ambiente (veja a seção abaixo)

6. Inicie o servidor:

```bash
npm run dev
```

## ⚙️ Configuração

Crie um arquivo `.env` na raiz do projeto baseado no `.env.example`:

```env
NODE_ENV=development
SERVER_HOST=localhost
SERVER_PORT=8000
JWT_SECRET=sua_chave_secreta_aqui
JWT_REFRESH_SECRET=sua_chave_secreta_refresh
DATABASE_URL=postgresql://user:password@localhost:5432/dbname
```

Para gerar uma senha forte digite:

```bash
openssl rand -hex 32
```
