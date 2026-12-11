# Revenda360

Sistema web de gestão para revendas de veículos, com várias lojas na mesma aplicação (multi-tenant).

## Módulos

Estoque, vendas, clientes, fornecedores, financeiro, relatórios, equipe, marcas e modelos, e um painel administrativo das revendas.

## Stack

Next.js, React, TypeScript, Tailwind CSS, Supabase (PostgreSQL com Row Level Security), Vitest e Playwright.

## Como rodar

```bash
npm install
cp .env.example .env.local   # preencha com as chaves do seu projeto Supabase
npm run dev
```

| Comando | O que faz |
|---|---|
| `npm run build` | Build de produção |
| `npm test` | Testes unitários |
| `npm run test:e2e` | Testes de ponta a ponta |
