# Loja System PRO Online — GitHub + Render

Este pacote já está preparado para subir no **GitHub** e publicar no **Render**.

## O que já está pronto
- `render.yaml` na raiz
- `package.json` com `npm start`
- `server.js` ajustado para proxy/HTTPS no Render
- banco SQLite configurado para usar `DB_PATH=/var/data/loja-system.sqlite`
- `.gitignore` para não enviar banco local e `node_modules`

## Importante sobre o banco
Este sistema usa **SQLite**. No Render, isso só fica estável com **Persistent Disk** em um serviço **pago**. Sem disco persistente, as lojas cadastradas podem sumir após restart ou novo deploy.

## Passo 1 — Subir no GitHub
1. Crie um repositório novo no GitHub.
2. Envie todos os arquivos deste ZIP para a raiz do repositório.
3. Confirme que estes arquivos ficaram na raiz:
   - `package.json`
   - `server.js`
   - `db.js`
   - `render.yaml`
   - pasta `public`

## Passo 2 — Criar o serviço no Render
1. No Render, clique em **New > Web Service**.
2. Conecte seu repositório do GitHub.
3. O Render deve identificar um app Node automaticamente.
4. Use estas configurações:
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Health Check Path:** `/health`
   - **Plan:** Starter ou superior

## Passo 3 — Variáveis de ambiente
Defina no Render:
- `NODE_ENV=production`
- `SESSION_SECRET` = gerar valor seguro
- `LICENSE_SECRET` = gerar valor seguro
- `ADMIN_USER=produtor`
- `ADMIN_PASSWORD` = sua senha forte
- `BASE_URL` = URL pública do Render, por exemplo `https://seu-app.onrender.com`
- `DB_PATH=/var/data/loja-system.sqlite`

## Passo 4 — Persistent Disk
No serviço do Render:
1. Abra **Disks** ou **Advanced** durante a criação.
2. Adicione um disco persistente.
3. Configure:
   - **Mount Path:** `/var/data`
   - **Tamanho:** 1 GB já atende para começar

## Passo 5 — Primeiro acesso
Depois do deploy:
- painel do produtor: `https://SEU-APP.onrender.com/admin-login.html`
- usuário padrão: `produtor`
- senha: a que você definiu em `ADMIN_PASSWORD`

## Links públicos das lojas
Cada loja cadastrada gera link neste formato:
- `https://SEU-APP.onrender.com/s/slug-da-loja`

## Recomendação profissional
Para produção real com muitas lojas, o ideal depois é migrar do SQLite para Postgres. Mas para começar online com poucas lojas, Render Starter + Persistent Disk funciona bem.
