# Gerador de Repertórios (Setlists)

Este é um sistema Web completo para gerenciar um catálogo de músicas e gerar automaticamente textos formatados de repertórios para bandas e equipes de louvor, incluindo a definição inteligente de tons baseados nos cantores (voz masculina ou feminina).

## 🚀 Tecnologias Utilizadas

Este projeto utiliza uma arquitetura *Monorepo*, separando claramente o Frontend e o Backend, mas mantendo-os num único projeto gerenciável.

* **Frontend:** Next.js, React, Tailwind CSS, shadcn/ui.
* **Backend:** NestJS, TypeScript, Prisma ORM.
* **Banco de Dados:** PostgreSQL (via Docker).

## 📂 Estrutura do Projeto

* `/api`: Código-fonte do servidor Backend (NestJS).
* `/web`: Código-fonte da interface Frontend (Next.js) - *em breve*.

## 🐳 Como rodar localmente (Desenvolvimento)

**1. Subir o Banco de Dados:**
Na raiz do projeto, execute o Docker Compose para iniciar o banco de dados PostgreSQL.
```bash
docker compose up -d
```

**2. Iniciar o Backend:**
```bash
cd api
npm install
npx prisma migrate dev
npm run start:dev
```
