# Arquitetura do Sistema de Músicas

## 1. Visão Geral
O sistema consiste em uma aplicação web para visualizar e gerenciar um repertório de músicas, exibindo informações como Nome, URL (link para cifra/áudio), Tom Masculino e Tom Feminino.

## 2. Decisão de Banco de Dados: PostgreSQL vs Google Sheets
**Recomendação:** Utilizar **PostgreSQL** como banco de dados principal.

* **Por que não o Google Sheets?** 
  Embora seja possível usar a API do Google Sheets como "banco de dados" (é uma prática comum para MVPs muito básicos), a longo prazo isso gera problemas:
  1. Performance ruim (latência alta da API do Google).
  2. Limites de requisições (rate limits).
  3. Dificuldade em criar consultas complexas, paginação, filtros e relacionamentos no futuro (ex: adicionar "usuários" ou "setlists").
* **A Abordagem Ideal:** 
  Criar o banco no **PostgreSQL** para ganho de robustez e velocidade. Para não perder o trabalho já feito na planilha, podemos criar um script de **seed (carga inicial)** que lerá os dados da sua planilha (via exportação CSV ou integração rápida) e populá-los-á no banco de dados novo.

## 3. Stack Tecnológico (Tech Stack)

### Frontend (Interface do Usuário)
* **Framework:** [Next.js](https://nextjs.org/) com React.
* **Estilização:** Tailwind CSS. É o padrão atual de mercado para desenvolver interfaces bonitas e responsivas rapidamente.
* **Componentes de UI:** shadcn/ui (recomendado). Oferece tabelas, modais e botões prontos, altamente customizáveis e com um visual muito limpo (Premium).
* **Gerenciamento de Estado/Requisição:** React Query (ou SWR) para consumo da API do Nest com cache, loading e error handling embutidos.

### Backend (API)
* **Framework:** [NestJS](https://nestjs.com/) com Node.js e TypeScript. Arquitetura robusta e escalável, excelente integração com bibliotecas.
* **ORM:** Prisma (Recomendado) ou TypeORM. O **Prisma** é atualmente a melhor escolha junto ao NestJS pela sua tipagem estrita e facilidade incrível de criar e alterar tabelas do PostgreSQL.

### Banco de Dados
* **Sistema:** PostgreSQL.
* **Hospedagem (Sugestões):** Supabase ou Neon Tech (ambos oferecem PostgreSQL gratuito e super fácil de usar para começarmos). Render ou Vercel para hospedar o Backend e Frontend.

### Infraestrutura e Deploy (Docker)
* O projeto será totalmente containerizado utilizando **Docker** e **Docker Compose**, o que garantirá que o ambiente de desenvolvimento local rode o banco de dados, a API e o frontend de forma consistente com apenas um comando.

### Testes (Quality Assurance)
* **Backend:** **Jest** (Padrão do NestJS) para testes unitários nas lógicas de validação de Setlist, e **Supertest** para testes E2E das rotas REST.
* **Frontend:** **Vitest** e **React Testing Library** aplicados aos componentes principais (como o gerador do texto do Repertório e o formulário de tons).

## 4. Estrutura de Dados (Modelo Inicial)

Tabela: `Song` (Música)
- `id` (UUID, Primary Key)
- `title` (String) - *Nome da música*
- `link` (String, opcional) - *URL original do Youtube/Cifra*
- `maleKey` (String, opcional) - *Tom Masculino (ex: A)*
- `femaleKey` (String, opcional) - *Tom Feminino (ex: C)*

Tabela: `Setlist` (Repertório / Evento)
- `id` (UUID, Primary Key)
- `name` (String) - *Nome do evento (ex: "Domingo Noite")*
- `date` (DateTime, opcional) - *Data do evento*
- `youtubePlaylistUrl` (String, opcional) - *Link gerado/colado da playlist com todas as músicas*

Tabela: `SetlistSong` (Músicas do Repertório - Tabela Relacional)
- `id` (UUID, Primary Key)
- `setlistId` (UUID, Foreign Key)
- `songId` (UUID, Foreign Key)
- `order` (Int) - *Posição da música na lista (1, 2, 3...)*
- `singerName` (String) - *Quem vai cantar (ex: "ANDRÉ", "DANI", "TODOS")*
- `keyUsed` (String) - *O tom definitivo escolhido para aquele cantor (ex: "Bb")*

## 5. Estrutura de Diretórios Proposta

Para garantir a escalabilidade e a separação de responsabilidades (Clean Architecture no Backend e Componentização no Frontend), utilizaremos a seguinte estrutura macro:

**Backend (`/api` - NestJS)**
```text
/api
  /src
    /songs       (Módulo: Controllers e Services de Músicas)
    /setlists    (Módulo: Controllers e Services de Repertórios)
    /prisma      (Service central do Prisma)
  /prisma
    schema.prisma (Modelagem do BD)
```

**Frontend (`/web` - Next.js)**
```text
/web
  /src
    /app         (App Router - Telas)
      /page.tsx  (Catálogo de Músicas)
      /setlists  (Página de Criação/Visualização)
    /components  (Componentes UI Shadcn e customizados)
    /services    (Chamadas HTTP para API NestJS)
    /lib         (Utilitários e formatação de texto)
```

## 6. Principais Bibliotecas Adicionais (NPM)

Além das ferramentas principais já citadas, instalaremos:

* **Backend:**
  * `@nestjs/config`: Para gerenciar variáveis de ambiente (`.env`).
  * `class-validator` e `class-transformer`: Para validação estrita dos DTOs (Dados de Entrada) dos *Setlists*.
  * `zod`: (Opcional) Pode ser usado junto ao Frontend para tipagem do contrato da API.

* **Frontend:**
  * `axios` ou `fetch` nativo com `react-query`: Para buscar e cachear os dados do servidor velozmente.
  * `lucide-react`: Biblioteca oficial de ícones, minimalista e que já vem casada com o `shadcn/ui`.
  * `date-fns`: Para manipulação e exibição de datas no formato PT-BR (para a exibição dos dias dos eventos).
  * `react-hook-form` com `@hookform/resolvers/zod`: Para validação super robusta do formulário de criação do Repertório (caso precise digitar os cantores).

## 7. Próximos Passos
1. Aprovar esta arquitetura revisada e o plano de implementação.
2. Criar os diretórios base e o `.docker-compose`.
3. Criar o repositório/pasta do **Backend** (`nest new api`) e configurar o banco com Prisma.
4. Fazer a importação dos dados do Google Sheets para dentro do banco de dados (Carga Inicial das `Songs`).
5. Criar o repositório/pasta do **Frontend** (`npx create-next-app`).
6. Montar as telas de listagem de músicas e a tela de **"Montar Repertório"**.
7. Gerar o texto formatado final para cópia.
