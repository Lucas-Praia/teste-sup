# Sistema de Cadastro de Empresas - Aurora EADI

## Stack Tecnológica
- **Frontend**: Next.js 14 (App Router), TypeScript, TailwindCSS, Shadcn/ui
- **Backend**: NestJS, TypeScript, Prisma ORM
- **Banco de Dados**: PostgreSQL
- **Autenticação**: JWT + Certificado Digital

## Estrutura do Projeto
```
/portal-empresa
├── /frontend (Next.js)
└── /backend (NestJS)
```

## Setup Rápido

### 1. Backend (NestJS)
```bash
cd backend
npm install
cp .env.example .env
# Configure DATABASE_URL no .env
npx prisma generate
npx prisma migrate dev
npm run start:dev
```

### 2. Frontend (Next.js)
```bash
cd frontend
npm install
cp .env.example .env.local
# Configure NEXT_PUBLIC_API_URL no .env.local
npm run dev
```

### 3. Banco de Dados (PostgreSQL no DBeaver)
- Host: localhost
- Port: 5432
- Database: aurora_eadi
- User: postgres
- Password: postgres

## Credenciais de Teste

### Usuário Interno
- Email: admin@aurora.com
- Senha: admin123

### Usuário Externo
- Email: despachante@empresa.com
- Senha: desp123

## Funcionalidades Implementadas

### ✅ Parte 01 - Sistema de Cadastro
- [x] Autenticação com JWT (simulando certificado digital)
- [x] Cadastro de Empresa Jurídica
- [x] Cadastro de Empresa Física
- [x] Cadastro de Empresa Estrangeira
- [x] Validação de CNPJ/CPF
- [x] Upload de documentos (PDF, PNG, JPG, JPEG)
- [x] Fluxo de aprovação (Externo → Aprovação → Interno)
- [x] Perfis: Despachante, Beneficiário, Consignatário, Armador, Agente de Carga, Transportadora
- [x] Sidebar com controle de permissões
- [x] Dashboard
- [x] Listagem de empresas (usuário interno)
- [x] Todas as validações e modais especificados

## Arquitetura

### Backend
- **Módulos**: Auth, Empresa, Usuario, Upload
- **Clean Architecture**: Controllers, Services, Repositories
- **Validações**: DTOs com class-validator
- **Segurança**: Guards JWT, Role-based access control

### Frontend
- **App Router**: Rotas organizadas por feature
- **Components**: Reutilizáveis com Shadcn/ui
- **State**: React Context + Hooks
- **Forms**: React Hook Form + Zod

## Endpoints API

### Autenticação
- POST `/auth/login` - Login
- POST `/auth/register` - Registro
- GET `/auth/profile` - Perfil do usuário

### Empresas
- POST `/empresas` - Cadastrar empresa
- GET `/empresas` - Listar empresas
- GET `/empresas/:id` - Buscar empresa
- PATCH `/empresas/:id` - Atualizar empresa
- PATCH `/empresas/:id/aprovar` - Aprovar empresa
- PATCH `/empresas/:id/reprovar` - Reprovar empresa

## Testes
```bash
# Backend
cd backend
npm run test

# Frontend
cd frontend
npm run test
```
