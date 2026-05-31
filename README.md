# eComm+ (MLK Up)

Aplicação web para vendedores de marketplace: cálculo de DIFAL, COGS, precificação e integração com Mercado Livre.

- **Produção:** https://mlkup.com.br
- **Preview Lovable:** https://mlkup.lovable.app

## 🛠️ Stack Tecnológico

| Layer | Tecnologia |
|-------|-----------|
| **Frontend** | React 18 + TypeScript + Vite |
| **Styling** | Tailwind CSS + shadcn/ui + Sonner |
| **Auth & Backend** | Supabase (Auth, Postgres com RLS, Edge Functions) |
| **Qualidade** | Vitest + ESLint + Playwright |
| **Deploy** | GitHub Actions + Lovable Cloud |

## 🧊 Congelamento funcional

O projeto está em fase de estabilização funcional. Antes de novas implementações, valide e corrija apenas fluxos existentes.

- Playbook: [`docs/functional-stabilization-playbook.md`](docs/functional-stabilization-playbook.md)
- Issue de controle: #229

## 🚀 Desenvolvimento Local

### Pré-requisitos
- Node.js 18+
- npm ou pnpm
- Conta Supabase (variáveis de ambiente do Lovable)

### Setup
```bash
# Instalar dependências
npm install

# Iniciar dev server (http://localhost:8080)
npm run dev

# Verificar code quality
npm run check:quality

# Executar testes unitários
npm run test         # Uma vez
npm run test:watch   # Watch mode

# Testes E2E
npm run test:e2e

# Build otimizado
npm run build        # Produção
npm run build:dev    # Desenvolvimento
```

### Variáveis de Ambiente
As credenciais Supabase são gerenciadas pelo **Lovable Cloud**:
- `VITE_SUPABASE_URL`
- `VITE_SUPABASE_PUBLISHABLE_KEY`

**⚠️ Nunca edite manualmente**. Atualizações via Lovable são sincronizadas automaticamente.

## 📦 Estrutura do Projeto

```
mlkup/
├── src/              # Código-fonte frontend
│   ├── components/   # Componentes React (shadcn/ui)
│   ├── hooks/        # Hooks customizados
│   ├── pages/        # Páginas da aplicação
│   └── integrations/ # Integrações (Supabase, APIs)
├── supabase/         # Backend Supabase
│   ├── migrations/   # Migrações SQL do banco
│   └── functions/    # Edge Functions (serverless)
├── tests/            # Testes unitários (Vitest)
├── e2e/              # Testes E2E (Playwright)
├── docs/             # Documentação operacional
└── .github/          # Workflows CI/CD
```

## 🔄 Deploy & CI/CD

### Frontend
- Deploy automático pelo **Lovable** ao salvar/publish
- Alterações em `src/` são refletidas automaticamente em produção

### Backend (Supabase)
- **Migrations** + **Edge Functions** disparam deploy automático via GitHub Actions
- Workflow: `.github/workflows/deploy-supabase-functions.yml`
- Acionado a cada push em `main` que toque `supabase/`

```bash
# Deploy local (requer Supabase CLI)
supabase db push              # Aplicar migrations
supabase functions deploy     # Deploy de functions
```

## 👨‍💼 Operação & Bootstrapping

### Criar Primeiro Admin

Após deploy em novo ambiente, promova o primeiro usuário a admin:

#### Método 1: Via SQL (Recomendado)
```sql
SELECT * FROM public.promote_user_to_admin_by_email('admin@empresa.com');
```

#### Método 2: Via Script
```bash
export DATABASE_URL="postgresql://postgres.<project>:<password>@aws-0-<region>.pooler.supabase.com:6543/postgres"
export BOOTSTRAP_ADMIN_EMAIL="admin@empresa.com"
./scripts/bootstrap-admin.sh
```

**Resposta esperada:**
```json
{
  "target_user_id": "...",
  "target_email": "admin@empresa.com",
  "was_promoted": true
}
```

**⚠️ Pré-requisitos:**
- Migrations aplicadas (`supabase db push`)
- Usuário já criado no Auth
- Acesso administrativo ao banco