# Rame Seishin Jutsu

Site do Rame Seishin Jutsu, com páginas sobre a arte marcial, eventos e galeria de fotos. O painel administrativo permite atualizar os eventos e as imagens do site.

[Acessar o site](https://rame-seishin-jutsu.vercel.app/)

O frontend usa HTML, CSS e JavaScript. O backend foi feito em Node.js e Express, com Supabase para autenticação, banco de dados e armazenamento de imagens. Rotas, controladores e modelos ficam separados em `backend/`.

## Rodar localmente

Use Node.js 24 e um projeto Supabase de desenvolvimento.

```bash
npm ci --prefix backend
```

Copie `backend/.env.example` para `backend/.env` e preencha as variáveis do Supabase e o UID da conta principal em `ID_ADMIN_PRINCIPAL`. Os arquivos SQL de configuração estão em `supabase/migrations/`.

Para usar a API local no site, defina `URL_BACKEND_PUBLICO=http://localhost:3000` no ambiente antes de gerar o build:

```bash
npm run build
npm start --prefix backend
```

Site: `http://localhost:3000/index.html`. Painel: `http://localhost:3000/admin`.

A chave privilegiada do Supabase fica apenas no backend. A conta principal precisa existir no Supabase Auth e estar confirmada.

## Documentação

- [Rotas da API](docs/API.md)
- [Organização do backend e banco de dados](docs/ARCHITECTURE.md)

O painel cuida de eventos, fotos e contas administrativas. Apenas a conta principal pode listar, excluir ou redefinir a senha dos outros administradores.
