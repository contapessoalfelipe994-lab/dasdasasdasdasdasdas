# 🌐 Como Publicar BarberPro na Hostinger

## ⚠️ Importante sobre Hostinger

A Hostinger oferece diferentes tipos de hospedagem:

1. **Hospedagem Compartilhada** - ❌ **NÃO suporta Node.js**
2. **VPS Cloud** - ✅ **Suporta Node.js** (precisa configurar)
3. **Cloud Hosting** - ⚠️ **Limitado para Node.js**

**Para este app, você precisa de um VPS da Hostinger!**

---

## 🎯 Opção 1: VPS da Hostinger (Recomendado)

### Passo 1: Contratar VPS

1. Acesse: https://www.hostinger.com.br/vps
2. Escolha um plano VPS (o mais barato geralmente é suficiente)
3. Complete o cadastro/pagamento
4. Aguarde a configuração (pode levar algumas horas)

### Passo 2: Acessar o VPS

Você receberá:
- **IP do servidor**
- **Usuário root** (ou criar usuário)
- **Senha** (ou chave SSH)

**Acesse via SSH:**

**Windows:**
1. Instale o **PuTTY** (https://www.putty.org/)
2. Ou use o **Windows Terminal** (se tiver Windows 10/11)
3. Execute:
   ```powershell
   ssh root@SEU_IP
   ```

**Mac/Linux:**
```bash
ssh root@SEU_IP
```

### Passo 3: Instalar Node.js no VPS

Depois de conectar ao VPS via SSH:

```bash
# Atualizar sistema
sudo apt update && sudo apt upgrade -y

# Instalar Node.js (versão 18 LTS)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Verificar instalação
node --version
npm --version

# Instalar PM2 (gerenciador de processos)
sudo npm install -g pm2
```

### Passo 4: Enviar Código para o VPS

**Opção A: Via Git (Recomendado)**

```bash
# No VPS
cd /var/www  # ou outra pasta de sua escolha
git clone https://github.com/SEU_USUARIO/barberpro.git
cd barberpro
npm install
npm run build
```

**Opção B: Via FTP/SFTP**

1. Use FileZilla ou WinSCP
2. Configure:
   - **Host:** SEU_IP
   - **Porta:** 22 (SFTP) ou 21 (FTP)
   - **Usuário:** root
   - **Senha:** sua senha
3. Faça upload de todos os arquivos do projeto

### Passo 5: Configurar App no VPS

```bash
# No VPS, na pasta do projeto
cd /var/www/barberpro  # ou onde você colocou o projeto

# Instalar dependências
npm install

# Fazer build
npm run build

# Configurar variável de ambiente
export NODE_ENV=production

# Testar se funciona
npm start
# (Pressione Ctrl+C para parar após testar)
```

### Passo 6: Configurar PM2 (Gerenciador de Processos)

```bash
# Iniciar app com PM2
pm2 start server.js --name barberpro

# Salvar configuração do PM2
pm2 save

# Configurar PM2 para iniciar automaticamente
pm2 startup
# (Siga as instruções que aparecerem)

# Ver status
pm2 status

# Ver logs
pm2 logs barberpro
```

### Passo 7: Configurar Firewall

```bash
# Permitir porta 3001 (ou a porta que você usar)
sudo ufw allow 3001/tcp

# Ou se não tiver UFW instalado
sudo iptables -A INPUT -p tcp --dport 3001 -j ACCEPT
```

### Passo 8: Configurar Domínio (Opcional)

1. No painel da Hostinger, vá em **Domínios**
2. Aponte seu domínio para o IP do VPS
3. Configure DNS (geralmente A record apontando para o IP)

---

## 🔧 Opção 2: Usar Nginx como Proxy Reverso (Recomendado)

Para usar porta 80 (HTTP) ou 443 (HTTPS):

### Instalar Nginx

```bash
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

### Configurar Nginx

```bash
sudo nano /etc/nginx/sites-available/barberpro
```

Cole este conteúdo (ajuste SEU_DOMINIO e porta):

```nginx
server {
    listen 80;
    server_name SEU_DOMINIO.com www.SEU_DOMINIO.com;

    location / {
        proxy_pass http://localhost:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Salve (Ctrl+X, Y, Enter) e ative:

```bash
sudo ln -s /etc/nginx/sites-available/barberpro /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl reload nginx
```

Agora seu app estará acessível em `http://SEU_DOMINIO.com`!

---

## 🔒 Configurar HTTPS (SSL) - Opcional mas Recomendado

### Usar Let's Encrypt (Gratuito)

```bash
# Instalar Certbot
sudo apt install certbot python3-certbot-nginx -y

# Obter certificado SSL
sudo certbot --nginx -d SEU_DOMINIO.com -d www.SEU_DOMINIO.com

# Renovação automática (já configurado)
sudo certbot renew --dry-run
```

---

## 📋 Checklist de Publicação na Hostinger

- [ ] Contratar VPS da Hostinger
- [ ] Acessar VPS via SSH
- [ ] Instalar Node.js
- [ ] Instalar PM2
- [ ] Enviar código (Git ou FTP)
- [ ] Instalar dependências (`npm install`)
- [ ] Fazer build (`npm run build`)
- [ ] Iniciar com PM2
- [ ] Configurar firewall
- [ ] (Opcional) Configurar Nginx
- [ ] (Opcional) Configurar domínio
- [ ] (Opcional) Configurar SSL

---

## 🆘 Problemas Comuns

### "Command not found: node"

**Solução:** Node.js não está instalado ou não está no PATH
```bash
# Reinstalar Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs
```

### "Port already in use"

**Solução:** Verificar qual processo está usando a porta
```bash
sudo lsof -i :3001
# Matar processo se necessário
sudo kill -9 PID
```

### "Cannot connect to VPS"

**Solução:** 
- Verificar se IP está correto
- Verificar firewall da Hostinger
- Verificar credenciais SSH

### App não inicia após reiniciar VPS

**Solução:** PM2 não configurado para iniciar automaticamente
```bash
pm2 startup
pm2 save
```

---

## 💡 Alternativa Mais Fácil

**Se a configuração do VPS parecer complicada, considere:**

- ✅ **Render.com** - Gratuito, muito mais fácil (veja `PUBLICAR-PASSO-A-PASSO.md`)
- ✅ **Railway.app** - Gratuito, muito fácil
- ✅ **Vercel** - Gratuito, fácil

Esses serviços são **especialmente feitos para apps Node.js** e são muito mais simples que configurar um VPS!

---

## 📊 Comparação

| Serviço | Facilidade | Custo | Node.js Nativo |
|---------|-----------|-------|----------------|
| Hostinger VPS | ⭐⭐ (Médio) | Pago | ✅ |
| Render.com | ⭐⭐⭐⭐⭐ (Muito Fácil) | Gratuito | ✅ |
| Railway.app | ⭐⭐⭐⭐⭐ (Muito Fácil) | Gratuito | ✅ |

---

## 📞 Suporte Hostinger

Se tiver dúvidas sobre o VPS da Hostinger:
- Chat ao vivo no painel
- Ticket de suporte
- Documentação: https://support.hostinger.com

---

**Boa sorte com a publicação! 🚀**
