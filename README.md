# STL — Gerador de título, thumb, descrição e pauta de podcast

App interno da Steal The Look. Você cola a transcrição de um episódio
(THE LOOK, Giro de Notícias, Um Dia de Trabalho Com ou Pauta Falada) e
o app gera:

1. 3 propostas de título (com 1 recomendada)
2. 3 propostas de texto para thumb
3. Descrição para YouTube e Spotify
4. Pauta para o site (texto completo, pronto pra publicar, focado em SEO)
   com descrição curta (até 150 caracteres) e foto de capa com nome de
   arquivo e alt otimizados
5. 3 opções de mensagem para o Manychat (DM)

## Estrutura

```
index.html       → frontend (React + Babel via CDN, sem build step)
api/generate.js  → serverless function que chama a API da Anthropic
vercel.json      → configuração da function
```

A chave da API (`ANTHROPIC_API_KEY`) nunca fica no navegador — ela vive
só na variável de ambiente da Vercel e é usada dentro de `api/generate.js`.

## Como publicar

### 1. Subir para o GitHub

```bash
cd stl-podcast-app
git init
git add .
git commit -m "primeira versão do gerador de podcast"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/stl-podcast-app.git
git push -u origin main
```

(Ou, mais simples: crie um repositório vazio no github.com, depois
arraste os arquivos pela interface web em "Add file → Upload files".)

### 2. Conectar na Vercel

1. Acesse vercel.com e faça login (pode usar a conta do GitHub).
2. Clique em "Add New… → Project".
3. Selecione o repositório `stl-podcast-app`.
4. Em "Environment Variables", adicione:
   - **Name**: `ANTHROPIC_API_KEY`
   - **Value**: sua chave gerada em console.anthropic.com
5. Clique em "Deploy".

Não precisa configurar build command nem output directory — é um
projeto estático com uma function, a Vercel detecta isso automaticamente.

### 3. Atualizações futuras

Qualquer push para a branch `main` (ou edição direto no GitHub) faz a
Vercel re-deployar automaticamente em ~1 minuto. Para editar:

1. Abra o arquivo no GitHub (ex: `index.html` ou `api/generate.js`).
2. Clique no ícone de lápis (editar).
3. Faça a alteração.
4. Commit direto na `main`.
5. Aguarde o deploy automático na Vercel.

## Gerar a API key da Anthropic

1. Acesse console.anthropic.com.
2. Vá em "API Keys".
3. Clique em "Create Key".
4. Copie a chave (começa com `sk-ant-...`) e cole na variável de ambiente
   `ANTHROPIC_API_KEY` na Vercel, como descrito acima.
