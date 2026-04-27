# 🌿 APUF – Feira Digital

**Associação dos Produtores Urbanos de Fernandópolis - SP**
*"Saudade de minha terra"*

---

## 📁 Estrutura Completa

```
apuf/
├── frontend/                         React 18 + Vite + Tailwind CSS
│   └── src/
│       ├── components/
│       │   ├── Header.jsx            Navegação + logo SVG APUF + auth
│       │   ├── Footer.jsx            Rodapé + Selo Responsabilidade Social
│       │   ├── ProductCard.jsx       Card com link ao detalhe + toast
│       │   ├── Toast.jsx             Sistema de notificações (success/error/info)
│       │   ├── Loading.jsx           Spinner e PageLoader
│       │   └── ScrollToTop.jsx       Reset de scroll ao trocar de página
│       ├── pages/
│       │   ├── Home.jsx              Hero + kit semana + destaques + diferenciais
│       │   ├── Produtos.jsx          Catálogo com busca, filtros e ordenação
│       │   ├── Produto.jsx           Detalhe do produto + produtos relacionados
│       │   ├── Carrinho.jsx          Carrinho + formulário de entrega + WhatsApp
│       │   ├── MeusPedidos.jsx       Histórico de pedidos do cliente logado
│       │   ├── Auth.jsx              Login e Cadastro de clientes
│       │   ├── Sobre.jsx             Sobre a APUF + Selo de Certificação SVG
│       │   ├── Contato.jsx           Formulário + link WhatsApp
│       │   ├── NotFound.jsx          Página 404 amigável
│       │   └── admin/
│       │       ├── Login.jsx         Login exclusivo do admin
│       │       ├── Layout.jsx        Sidebar + mobile header do painel
│       │       ├── Dashboard.jsx     Métricas + pedidos recentes
│       │       ├── Produtos.jsx      CRUD completo com upload de imagem
│       │       ├── Pedidos.jsx       Lista, detalhe e atualização de status
│       │       ├── Estoque.jsx       Controle com alertas visuais
│       │       └── Relatorios.jsx    Gráfico de barras + ranking de produtos
│       ├── context/
│       │   ├── CartContext.jsx       Estado global do carrinho (localStorage)
│       │   └── AuthContext.jsx       Estado global de autenticação (JWT)
│       ├── services/
│       │   ├── api.js                Axios + interceptor de 401
│       │   ├── index.js              produtosService, pedidosService, etc.
│       │   └── whatsapp.js           Geração de link + mensagem formatada
│       └── hooks/index.js            useProdutos, useDebounce, usePaginacao
│
├── backend/                          Spring Boot 3.2 + PostgreSQL + JWT
│   └── src/main/java/com/apuf/
│       ├── config/
│       │   ├── SecurityConfig.java        Spring Security + CORS + rotas públicas
│       │   ├── CloudinaryConfig.java      Bean do Cloudinary
│       │   ├── DataInitializer.java       Seed: admin + 16 produtos ao iniciar
│       │   └── GlobalExceptionHandler.java  Respostas de erro padronizadas
│       ├── security/
│       │   ├── JwtService.java            Gera e valida tokens JWT
│       │   └── JwtAuthFilter.java         Filtro de autenticação stateless
│       ├── model/
│       │   ├── Usuario.java               Entidade + UserDetails (Spring)
│       │   ├── Produto.java               Entidade com categorias enum
│       │   ├── Pedido.java                Entidade com status + auditoria
│       │   └── ItemPedido.java            Item com snapshot de preço
│       ├── dto/
│       │   ├── AuthDTO.java               Login/Register Request + AuthResponse
│       │   ├── ProdutoDTO.java            Request + Response com factory method
│       │   ├── PedidoDTO.java             Create/Status Request + Response
│       │   └── DashboardDTO.java          Métricas, VendaDia, ProdutoVendido
│       ├── repository/
│       │   ├── ProdutoRepository.java     Busca com JPQL, mais vendidos
│       │   ├── PedidoRepository.java      Count por dia, total vendido
│       │   └── UsuarioRepository.java     findByEmail, existsByEmail
│       ├── service/
│       │   ├── AuthService.java           Login, registro, buildResponse
│       │   ├── ProdutoService.java        CRUD + upload Cloudinary + estoque
│       │   ├── PedidoService.java         Criar (decrementa estoque) + status
│       │   └── DashboardService.java      Métricas + vendas por dia
│       └── controller/
│           ├── AuthController.java        /api/auth/login, /register, /me
│           ├── ProdutoController.java     /api/produtos (GET público, resto ADMIN)
│           ├── PedidoController.java      POST público, GET/PATCH ADMIN
│           └── DashboardController.java   /api/dashboard/* (ADMIN)
│
├── docker-compose.yml                Stack completa: postgres + backend + frontend
└── README.md
```

---

## 🚀 Rodando Localmente

### Opção A — Docker (recomendado)

```bash
git clone <repo>
cd apuf

# Copie e configure variáveis
cp frontend/.env.example frontend/.env.local
# Edite com suas credenciais Cloudinary

# Suba tudo
docker compose up --build

# Acesse:
# → Frontend:  http://localhost:3000
# → Backend:   http://localhost:8080/api
# → Admin:     http://localhost:3000/admin/login
```

### Opção B — Manual

**Backend:**
```bash
cd backend/
export DATABASE_URL=jdbc:postgresql://localhost:5432/apuf
export DATABASE_USER=postgres
export DATABASE_PASSWORD=postgres
export JWT_SECRET=apuf-secret-2025-minimo-32-caracteres
export CLOUDINARY_CLOUD_NAME=seu-cloud
export CLOUDINARY_API_KEY=sua-key
export CLOUDINARY_API_SECRET=seu-secret
export CORS_ORIGINS=http://localhost:3000

mvn spring-boot:run
# → API em http://localhost:8080
# → Admin criado: admin@apuf.com.br / apuf2025
```

**Frontend:**
```bash
cd frontend/
cp .env.example .env.local
npm install
npm run dev
# → App em http://localhost:3000
```

---

## 🌐 Deploy em Produção

### Frontend → Vercel
1. Conecte o repositório no [vercel.com](https://vercel.com)
2. Root Directory: `frontend`
3. Variáveis de ambiente:
   ```
   VITE_API_URL=https://apuf-api.onrender.com/api
   VITE_WHATSAPP_ADMIN=5517999999999
   ```

### Backend → Render
1. Novo Web Service no [render.com](https://render.com)
2. Root Directory: `backend`
3. Build: `mvn clean package -DskipTests`
4. Start: `java -jar target/apuf-backend-1.0.0.jar`
5. Variáveis de ambiente (DATABASE_URL, JWT_SECRET, Cloudinary...)

### Banco → Neon (gratuito)
1. Crie projeto em [neon.tech](https://neon.tech)
2. Copie a connection string PostgreSQL
3. Use como `DATABASE_URL` no Render

### Imagens → Cloudinary (gratuito)
1. Crie conta em [cloudinary.com](https://cloudinary.com)
2. Copie Cloud Name, API Key e API Secret
3. Configure nas variáveis do Render

---

## 🔐 Credenciais Padrão (desenvolvimento)

| Perfil | E-mail | Senha |
|---|---|---|
| Admin | admin@apuf.com.br | apuf2025 |

> ⚠️ **Troque a senha e o JWT_SECRET antes de ir para produção!**

---

## 📡 Endpoints da API

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| POST | /api/auth/login | Público | Login |
| POST | /api/auth/register | Público | Cadastro de cliente |
| GET | /api/auth/me | Autenticado | Dados do usuário |
| GET | /api/produtos | Público | Lista produtos (com filtros) |
| GET | /api/produtos/:id | Público | Detalhe do produto |
| POST | /api/produtos | ADMIN | Criar produto |
| PUT | /api/produtos/:id | ADMIN | Editar produto |
| DELETE | /api/produtos/:id | ADMIN | Remover produto |
| POST | /api/produtos/:id/imagem | ADMIN | Upload imagem (Cloudinary) |
| POST | /api/pedidos | Público | Criar pedido (guest ou logado) |
| GET | /api/pedidos | ADMIN | Listar pedidos |
| PATCH | /api/pedidos/:id/status | ADMIN | Atualizar status |
| GET | /api/pedidos/meus | Cliente | Meus pedidos |
| GET | /api/dashboard/metricas | ADMIN | Métricas |
| GET | /api/dashboard/vendas-por-dia | ADMIN | Gráfico de vendas |
| GET | /api/dashboard/mais-vendidos | ADMIN | Ranking de produtos |

---

## 🎨 Design System

| Elemento | Cor | Hex |
|---|---|---|
| Primário | Azul APUF | `#1a3fa0` |
| Ação | Laranja | `#e65100` |
| Natureza | Verde | `#2e7d32` |
| Fundo | Creme | `#f9f7f2` |
| Texto secundário | Cinza-azul | `#5a6a7a` |

---

## 📱 Funcionalidades

### Cliente (sem conta)
- Navegar e buscar produtos
- Filtrar por categoria (Verduras, Legumes, Frutas, Kits)
- Ver estoque disponível em tempo real
- Adicionar ao carrinho (salvo no localStorage)
- Finalizar pedido via WhatsApp com mensagem automática

### Cliente (com conta)
- Tudo acima + histórico de pedidos
- Repetir pedido anterior com um clique

### Administrador
- Dashboard: total vendido, pedidos do dia, alertas de estoque
- CRUD de produtos com upload de imagem (Cloudinary)
- Gestão de pedidos com atualização de status
- Controle de estoque com alertas visuais (baixo/esgotado)
- Relatórios: gráfico de barras por dia + ranking de produtos
- Contato direto com cliente via WhatsApp pelo painel

---

## ⚙️ Variáveis de Ambiente

### Frontend (`.env.local`)
```env
VITE_API_URL=http://localhost:8080/api
VITE_WHATSAPP_ADMIN=5517999999999
```

### Backend
```env
DATABASE_URL=jdbc:postgresql://localhost:5432/apuf
DATABASE_USER=apuf_user
DATABASE_PASSWORD=apuf_pass
JWT_SECRET=minimo-32-caracteres-troque-em-producao-2025
CLOUDINARY_CLOUD_NAME=seu-cloud-name
CLOUDINARY_API_KEY=sua-api-key
CLOUDINARY_API_SECRET=seu-api-secret
CORS_ORIGINS=http://localhost:3000
PORT=8080
```

---

*Desenvolvido com 🌿 para os produtores urbanos de Fernandópolis - SP*
