# 🚂 Como Publicar no Railway.app

Guia passo a passo para publicar o BarberPro no Railway.

## ✅ Passo 1: Criar Conta no Railway

1. Acesse: https://railway.app
2. Clique em **"Start a New Project"**
3. Faça login com sua conta **GitHub** (mais fácil)

---

## ✅ Passo 2: Conectar Repositório GitHub

⚠️ **IMPORTANTE:** Seu código precisa estar no GitHub primeiro!

**Se ainda não está no GitHub:**
1. Veja o guia: `INSTALAR-GIT-E-PUBLICAR.md`
2. Ou use o GitHub Desktop (mais fácil)

**Depois que estiver no GitHub:**

1. No Railway, clique em **"New Project"**
2. Selecione **"Deploy from GitHub repo"**
3. Autorize o Railway a acessar seu GitHub (se pedir)
4. Escolha o repositório `barberpro` (ou o nome que você usou)
5. Clique em **"Deploy Now"**

---

## ✅ Passo 3: Configurar Variáveis de Ambiente

Depois que o projeto for criado:

1. Clique no projeto
2. Vá em **"Variables"** (no menu lateral)
3. Adicione:
   - **Key:** `NODE_ENV`
   - **Value:** `production`
4. Clique em **"Add"**

**O Railway já fornece a variável `PORT` automaticamente!** ✅

---

## ✅ Passo 4: Configurar Build Settings (Importante!)

1. Clique no serviço (geralmente aparece "Deploy from GitHub")
2. Vá em **"Settings"** (no menu superior)
3. Role até **"Build Command"**
4. Configure:
   - **Build Command:** `npm install && npm run build`
5. Role até **"Start Command"**
6. Configure:
   - **Start Command:** `node server.js`
7. Clique em **"Save"** ou as mudanças são salvas automaticamente

---

## ✅ Passo 5: Aguardar Deploy

O Railway vai:
1. Instalar dependências (`npm install`)
2. Fazer build do frontend (`npm run build`)
3. Iniciar o servidor (`node server.js`)

**Isso leva 3-5 minutos na primeira vez.**

Você pode ver o progresso na aba **"Deployments"**.

---

## ✅ Passo 6: Acessar seu App!

Quando o deploy estiver concluído:

1. Vá em **"Settings"**
2. Role até **"Domains"**
3. Clique em **"Generate Domain"** (se não tiver um)
4. Você receberá uma URL tipo: `https://seu-app.railway.app`

**Pronto!** Seu app está online! 🎉

---

## 🔄 Atualizar o App Depois

Sempre que fizer mudanças:

1. No terminal, na pasta do projeto:
   ```powershell
   git add .
   git commit -m "Descrição das mudanças"
   git push
   ```

2. Railway faz deploy **automaticamente**! (aguarde 2-3 minutos)

---

## 🆘 Solução de Problemas

### ❌ Erro: "Build failed"

**Causa comum:** Build command ou start command incorreto

**Solução:**
1. Vá em **Settings** > **Build Command**
2. Certifique-se que está: `npm install && npm run build`
3. Vá em **Settings** > **Start Command**
4. Certifique-se que está: `node server.js`
5. Salve e aguarde novo deploy

### ❌ Erro: "Cannot find module"

**Solução:**
1. Verifique se `package.json` tem todas as dependências
2. Railway instala automaticamente com `npm install`
3. Veja os logs em **"Deployments"** > **"View Logs"**

### ❌ Erro: "Port already in use"

**Solução:**
- O Railway fornece a porta automaticamente via `process.env.PORT`
- O `server.js` já está configurado para usar `process.env.PORT || 3001`
- **Não precisa fazer nada!** ✅

### ❌ App não carrega

**Solução:**
1. Veja os logs: **Deployments** > clique no último deploy > **View Logs**
2. Verifique se o build foi concluído
3. Verifique se o servidor iniciou (procure por "Servidor BarberPro rodando")
4. Teste a URL: `https://seu-app.railway.app/api/health`

---

## 📋 Checklist Railway

- [ ] Conta criada no Railway
- [ ] Repositório no GitHub
- [ ] Projeto conectado ao GitHub no Railway
- [ ] Variável `NODE_ENV=production` configurada
- [ ] Build Command: `npm install && npm run build`
- [ ] Start Command: `node server.js`
- [ ] Deploy concluído com sucesso
- [ ] Domínio gerado e funcionando
- [ ] Testado acessando a URL

---

## 💡 Dicas

### Domínio Personalizado

1. Vá em **Settings** > **Domains**
2. Clique em **"Custom Domain"**
3. Digite seu domínio (ex: `barberpro.com`)
4. Configure o DNS conforme instruções

### Ver Logs em Tempo Real

1. Vá em **Deployments**
2. Clique no último deploy
3. Clique em **"View Logs"**
4. Veja tudo que está acontecendo!

### Monitoramento

O Railway mostra:
- Status do deploy
- Uso de recursos
- Logs em tempo real
- Histórico de deploys

---

## 📱 Depois de Publicar

1. Acesse a URL fornecida pelo Railway
2. Cadastre-se como **PROPRIETÁRIO**
3. Configure sua barbearia
4. Instale o app no celular (botão nas Configurações)
5. Compartilhe código de convite com barbeiros

---

## 🔗 Link de Instalação

Seu link de instalação será:
```
https://seu-app.railway.app/install
```

Compartilhe com seus clientes! 📱✨

---

**Boa sorte com sua barbearia online! 🚂💇‍♂️**
