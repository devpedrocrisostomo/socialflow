# SocialFlow

[![CI](https://github.com/devpedrocrisostomo/socialflow/actions/workflows/ci.yml/badge.svg)](https://github.com/devpedrocrisostomo/socialflow/actions/workflows/ci.yml)

Sistema web de gestão para assistência social: famílias, atendimentos, visitas, encaminhamentos e relatórios em um só lugar.

**[Ver demonstração](https://devpedrocrisostomo.github.io/socialflow/)**. A versão publicada funciona em modo demo, com dados fictícios salvos no navegador.

Para entrar na demonstração, use `admin@socialflow.com.br` com a senha `123456`.

![Painel do SocialFlow com indicadores, gráficos e visitas pendentes](docs/painel.png)

## Funcionalidades

- Cadastro de famílias e membros, com bloqueio de CPF duplicado.
- Registro de atendimentos, visitas e encaminhamentos.
- Painel com gráficos e busca global.
- Relatórios em PDF gerados no navegador.
- Login com JWT e modo escuro.

## Tecnologias

| Camada | Ferramentas |
| :--- | :--- |
| Frontend | React, Vite, Tailwind CSS, Recharts, Axios, jsPDF |
| Backend | Node.js, Express, JWT, bcryptjs |
| Banco | PostgreSQL com Prisma |

## Estrutura

```text
api/       API Express: rotas, controllers e autenticação
prisma/    Modelo do banco e dados de teste
src/       Aplicação React
```

## Como executar

Você precisa de Node.js 20 ou superior. Para usar a API, precisa também de um PostgreSQL ativo.

### Só o frontend, em modo demo

```bash
npm install
npm run dev
```

Abra `http://localhost:5173/socialflow/?demo=true`.

### Com a API e o banco

```bash
cp .env.example .env      # ajuste DATABASE_URL e JWT_SECRET
npm install
npx prisma db push
npm run db:seed           # recria os dados de teste
npm run server            # API em http://localhost:5000
npm run dev               # em outro terminal
```

Abra `http://localhost:5173/socialflow/?demo=false`.

## Acesso de teste

Contas fictícias criadas pelo seed, todas com a senha `123456`:

| Perfil | E-mail |
| :--- | :--- |
| Administrador | `admin@socialflow.com.br` |
| Assistente social | `maria@socialflow.com.br` |
| Assistente social | `joao@socialflow.com.br` |

Use essas contas somente em ambiente local.

## Autor

Pedro Crisóstomo · [LinkedIn](https://www.linkedin.com/in/pedro-cris%C3%B3stomo-190191326) · [GitHub](https://github.com/devpedrocrisostomo)
