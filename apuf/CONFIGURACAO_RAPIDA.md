# ⚡ Configuração Rápida – APUF Feira Digital

## 1. Pré-requisitos

| Ferramenta | Versão | Download |
|---|---|---|
| Node.js | 18+ | https://nodejs.org |
| Java (Temurin) | 17 | https://adoptium.net |
| Maven | 3.9+ | https://maven.apache.org |
| Docker (opcional) | 24+ | https://docker.com |

---

## 2. Contas gratuitas necessárias

### Cloudinary (imagens dos produtos)
1. Acesse https://cloudinary.com → **Sign Up Free**
2. No Dashboard, anote:
   - **Cloud Name** (ex: `minha-apuf`)
   - **API Key** (ex: `123456789012345`)
   - **API Secret** (ex: `AbCdEfGhIj...`)

### Neon (banco de dados – para produção)
1. Acesse https://neon.tech → **Start Free**
2. Crie projeto → anote a **Connection String**:
   ```
   postgresql://user:pass@ep-xxx.us-east-2.aws.neon.tech/neondb?sslmode=require
   ```
   Para Spring Boot, troque `postgresql://` por `jdbc:postgresql://`

---

## 3. Rodando com Docker (mais fácil)

```bash
# 1. Entre na pasta do projeto
cd apuf/

# 2. Crie arquivo de variáveis do Docker
cat > .env << 'ENV'
CLOUDINARY_CLOUD_NAME=seu-cloud-name
CLOUDINARY_API_KEY=sua-api-key
CLOUDINARY_API_SECRET=seu-api-secret
ENV

# 3. Suba tudo
docker compose up --build

# Pronto! Acesse:
# 🛍  Loja:   http://localhost:3000
# ⚙️  API:    http://localhost:8080/api/produtos
# 🔑  Admin:  http://localhost:3000/admin/login
#             Email: admin@apuf.com.br
#             Senha: apuf2025
```

---

## 4. Rodando manualmente

### Backend

```bash
cd apuf/backend/

# Linux/Mac:
export DATABASE_URL="jdbc:postgresql://localhost:5432/apuf"
export DATABASE_USER="postgres"
export DATABASE_PASSWORD="postgres"
export JWT_SECRET="apuf-chave-secreta-2025-fernandopolis"
export CLOUDINARY_CLOUD_NAME="seu-cloud-name"
export CLOUDINARY_API_KEY="sua-api-key"
export CLOUDINARY_API_SECRET="seu-api-secret"
export CORS_ORIGINS="http://localhost:3000"

# Windows (PowerShell):
$env:DATABASE_URL = "jdbc:postgresql://localhost:5432/apuf"
# ... (mesma lógica)

# Rodar:
mvn spring-boot:run

# Na primeira execução cria automaticamente:
# ✅ Tabelas no banco
# ✅ Admin: admin@apuf.com.br / apuf2025
# ✅ 16 produtos de exemplo
```

### Frontend

```bash
cd apuf/frontend/

# Copiar e editar variáveis
cp .env.example .env.local
# Edite o arquivo .env.local:
# VITE_API_URL=http://localhost:8080/api
# VITE_WHATSAPP_ADMIN=5517999999999   ← número do WhatsApp da APUF

npm install
npm run dev

# Acesse: http://localhost:3000
```

---

## 5. Deploy em produção

### Frontend → Vercel (gratuito)

```
1. github.com → suba o projeto
2. vercel.com → Import Project → selecione seu repo
3. Root Directory: frontend
4. Framework Preset: Vite
5. Variáveis de Ambiente:
   VITE_API_URL        = https://SEU-BACKEND.onrender.com/api
   VITE_WHATSAPP_ADMIN = 5517999999999
6. Deploy ✅
```

### Backend → Render (gratuito)

```
1. render.com → New → Web Service
2. Conecte seu repositório
3. Root Directory: backend
4. Build Command: mvn clean package -DskipTests
5. Start Command: java -jar target/apuf-backend-1.0.0.jar
6. Variáveis de Ambiente:
   DATABASE_URL         = jdbc:postgresql://SEU-NEON.neon.tech/neondb?sslmode=require
   DATABASE_USER        = seu-user-neon
   DATABASE_PASSWORD    = sua-senha-neon
   JWT_SECRET           = chave-super-secreta-minimo-32-chars-2025
   CLOUDINARY_CLOUD_NAME = seu-cloud-name
   CLOUDINARY_API_KEY   = sua-api-key
   CLOUDINARY_API_SECRET = seu-api-secret
   CORS_ORIGINS         = https://SEU-FRONTEND.vercel.app
7. Deploy ✅
```

---

## 6. Primeiros passos após o deploy

1. **Acesse o painel admin:** `https://seu-site.vercel.app/admin/login`
2. **Login:** `admin@apuf.com.br` / `apuf2025`
3. **Troque a senha** nas configurações do perfil
4. **Cadastre produtos reais** com fotos (Admin → Produtos → Novo Produto)
5. **Configure o WhatsApp** do número da APUF na variável `VITE_WHATSAPP_ADMIN`
6. **Teste um pedido** acessando a loja como cliente

---

## 7. Suporte e dúvidas

- Erro de CORS? Verifique a variável `CORS_ORIGINS` no backend
- Imagem não sobe? Confirme as credenciais do Cloudinary
- Banco não conecta? Verifique a `DATABASE_URL` com `?sslmode=require` (Neon)
- JWT inválido? Certifique-se que `JWT_SECRET` tem no mínimo 32 caracteres

---

*APUF – Associação dos Produtores Urbanos de Fernandópolis - SP* 🌿
