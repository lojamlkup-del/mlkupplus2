# Contributing Guide

Obrigado por querer contribuir com o **MLK Up (eComm+)**! Este documento descreve como colaborar de forma efetiva.

## 📋 Índice
1. [Código de Conduta](#código-de-conduta)
2. [Setup Local](#setup-local)
3. [Fluxo de Contribuição](#fluxo-de-contribuição)
4. [Padrões de Código](#padrões-de-código)
5. [Testes](#testes)
6. [Commits & PRs](#commits--prs)
7. [Boas Práticas & Segurança](#boas-práticas--segurança)

---

## Código de Conduta

### Princípios
- ✅ Respeito mútuo e inclusão
- ✅ Feedback construtivo
- ✅ Colaboração em vez de competição
- ✅ Foco na qualidade e segurança

### O que não é tolerado
- ❌ Assédio, discriminação ou linguagem abusiva
- ❌ Spam ou conteúdo irrelevante
- ❌ Violação de privacidade/segurança
- ❌ Divulgação de vulnerabilidades em público

**Reporte violações:** contato@mlkup.com.br

---

## Setup Local

### Pré-requisitos
```bash
node --version    # v18+ requerido
npm --version     # v9+
git --version
```

### Clonar & Instalar
```bash
git clone https://github.com/lojamlkup-del/remix-of-milhas-navigator.git
cd mlkup

npm install
npm run dev  # http://localhost:8080
```

### Configurar Supabase Localmente

```bash
# Instalar Supabase CLI
npm install -g supabase

# Configurar projeto
supabase login
supabase init

# Iniciar Supabase localmente
supabase start

# Aplicar migrations
supabase db push

# Ver status
supabase status
```

### Variáveis de Ambiente
```bash
# Criar .env.local
cp .env .env.local

# Adicionar credenciais Supabase (do `supabase status`)
VITE_SUPABASE_URL=http://localhost:54321
VITE_SUPABASE_PUBLISHABLE_KEY=your-anon-key
```

### Verificar Setup
```bash
npm run lint    # Sem erros?
npm run test    # Testes passam?
npm run build   # Build sucede?
```

---

## Fluxo de Contribuição

### 1. Criar uma Issue Primeiro
```markdown
**Título:** Breve descrição do problema/feature

**Descrição:**
- O que é o problema?
- Por que é importante?
- Como reproduzir? (se bug)
- Screenshots/gifs (se UI)

**Aceitação:**
- [ ] Critério 1
- [ ] Critério 2
```

### 2. Criar Feature Branch
```bash
# Sempre a partir de main e atualizado
git checkout main
git pull origin main

# Criar branch com nomenclatura clara
git checkout -b feat/add-mfa-authentication
# ou
git checkout -b fix/login-button-alignment
# ou
git checkout -b docs/improve-api-docs
```

### 3. Trabalhar no Código

Seguir [Padrões de Código](#padrões-de-código) abaixo.

```bash
# Enquanto desenvolve
npm run dev

# Verificar qualidade regularmente
npm run lint
npm run test:watch
```

### 4. Fazer Commit com Conventional Commits

```bash
git add .
git commit -m "feat: add two-factor authentication

- Adicionar TOTP authentication flow
- Atualizar UI com QR code
- Adicionar testes para auth flow
- Docs: atualizar guia de segurança"
```

### 5. Push & Criar Pull Request

```bash
git push origin feat/add-mfa-authentication
```

**No GitHub:**
1. Clique em "Create Pull Request"
2. Preencha template completo
3. Aguarde CI/CD (ESLint, Tests, Build)
4. Solicite review a um maintainer

---

## Padrões de Código

### TypeScript Strict Mode

```typescript
// ✅ Correto - tipos explícitos
interface User {
  id: string;
  email: string;
  role: 'admin' | 'user';
}

function getUser(id: string): Promise<User> {
  // ...
}

// ❌ Evitar - tipos implícitos
const user = getUser(id);  // any!
function update(data) {    // any!
  return data;
}
```

### React & Hooks

```typescript
// ✅ Correto - custom hook bem estruturado
import { useState, useCallback } from 'react';

export function useForm<T extends Record<string, any>>(initialValues: T) {
  const [values, setValues] = useState(initialValues);
  
  const handleChange = useCallback((e: React.ChangeEvent<HTMLInputElement>) => {
    const { name, value } = e.target;
    setValues(prev => ({ ...prev, [name]: value }));
  }, []);

  return { values, handleChange };
}

// ✅ Uso correto
function LoginForm() {
  const { values, handleChange } = useForm({ email: '', password: '' });
  return (
    <form>
      <input name="email" value={values.email} onChange={handleChange} />
      <input name="password" value={values.password} onChange={handleChange} />
    </form>
  );
}

// ❌ Evitar - lógica complexa no componente
function LoginForm() {
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');
  const [errors, setErrors] = useState({});
  const [loading, setLoading] = useState(false);
  // ... muita lógica aqui
}
```

### Componentes Reutilizáveis

```typescript
// ✅ Correto - componente genérico e reutilizável
import { Button } from '@/components/ui/button';

interface PrimaryButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  loading?: boolean;
  icon?: React.ReactNode;
}

export function PrimaryButton({ loading, icon, children, ...props }: PrimaryButtonProps) {
  return (
    <Button disabled={loading} {...props}>
      {icon && <span className="mr-2">{icon}</span>}
      {loading ? 'Carregando...' : children}
    </Button>
  );
}

// ✅ Uso
<PrimaryButton loading={isSubmitting} icon={<SaveIcon />}>
  Salvar
</PrimaryButton>

// ❌ Evitar - componente muito específico
export function SaveProductButton() {
  return <button className="bg-blue-500">Salvar Produto</button>;
}
```

### Estilos & Tailwind

```typescript
// ✅ Correto - utility classes bem organizadas
<div className="flex items-center justify-between gap-4 p-4 rounded-lg bg-white shadow-sm">
  <span className="text-sm font-medium text-gray-700">Total</span>
  <span className="text-lg font-bold text-gray-900">R$ 1.234,56</span>
</div>

// ✅ Usar clsx para classes condicionais
import { clsx } from 'clsx';

interface AlertProps {
  variant: 'success' | 'error' | 'warning';
}

export function Alert({ variant }: AlertProps) {
  return (
    <div className={clsx(
      'p-4 rounded-lg',
      {
        'bg-green-100 text-green-700': variant === 'success',
        'bg-red-100 text-red-700': variant === 'error',
        'bg-yellow-100 text-yellow-700': variant === 'warning',
      }
    )}>
      {/* ... */}
    </div>
  );
}

// ❌ Evitar - strings condicionais complicadas
className={isError ? 'p-4 rounded-lg bg-red-100 text-red-700' : 'p-4 rounded-lg bg-gray-100'}
```

### Supabase Integration

```typescript
// ✅ Correto - cliente tipado
import { SupabaseClient } from '@supabase/supabase-js';

interface Product {
  id: string;
  name: string;
  price: number;
}

async function getProducts(supabase: SupabaseClient) {
  const { data, error } = await supabase
    .from('products')
    .select('*')
    .eq('active', true);

  if (error) throw new Error(error.message);
  return data as Product[];
}

// ❌ Evitar - sem tipos ou error handling
async function getProducts() {
  return supabase.from('products').select('*');
}
```

---

## Testes

### Estrutura de Testes

```typescript
// ✅ Correto - testes bem organizados
import { describe, it, expect, beforeEach } from 'vitest';
import { useForm } from '@/hooks/useForm';
import { renderHook, act } from '@testing-library/react';

describe('useForm hook', () => {
  it('deve inicializar com valores padrão', () => {
    const { result } = renderHook(() => useForm({ email: '', password: '' }));
    expect(result.current.values).toEqual({ email: '', password: '' });
  });

  it('deve atualizar valor do campo', () => {
    const { result } = renderHook(() => useForm({ email: '' }));
    
    act(() => {
      result.current.handleChange({
        target: { name: 'email', value: 'test@example.com' }
      } as any);
    });

    expect(result.current.values.email).toBe('test@example.com');
  });

  it('deve resetar valores', () => {
    const { result } = renderHook(() => useForm({ email: 'test@example.com' }));
    
    act(() => {
      result.current.reset();
    });

    expect(result.current.values.email).toBe('');
  });
});
```

### Rodar Testes

```bash
# Uma vez
npm run test

# Watch mode (durante desenvolvimento)
npm run test:watch

# Com coverage
npm run test -- --coverage

# Teste específico
npm run test -- useForm
```

### Coverage Mínimo

```json
{
  "branches": 80,
  "functions": 80,
  "lines": 80,
  "statements": 80
}
```

---

## Commits & PRs

### Formato de Commits (Conventional Commits)

```
<tipo>(<escopo>): <assunto>

<corpo>

<rodapé>
```

**Tipos permitidos:**
- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Alterações em documentação
- `style:` Formatação (sem lógica)
- `refactor:` Refatoração sem alterar funcionalidade
- `perf:` Melhoria de performance
- `test:` Adicionar/alterar testes
- `chore:` Dependências, build, etc

**Exemplos:**
```bash
git commit -m "feat(auth): adicionar autenticação MFA com TOTP"
git commit -m "fix(calculator): corrigir cálculo de DIFAL para estados especiais"
git commit -m "docs(runbook): adicionar troubleshooting de database"
git commit -m "refactor(api): extrair lógica de autenticação para serviço"
```

### Template de PR

```markdown
## 📝 Descrição
Breve descrição do que muda.

## 🎯 Tipo de Mudança
- [ ] Bug fix
- [ ] Nova feature
- [ ] Breaking change
- [ ] Alteração de docs

## 🧪 Como Testar
Passos para testar a mudança localmente.

## ✅ Checklist
- [ ] Código segue os padrões do projeto
- [ ] Testes passam (`npm run test`)
- [ ] Sem console.log ou debug code
- [ ] Sem hardcoded secrets
- [ ] Screenshots (se UI change)
- [ ] Documentação atualizada

## 🔗 Relacionado
Fecha #issue-number
```

---

## Boas Práticas & Segurança

### 🔐 Nunca Fazer

```typescript
// ❌ Expor secrets
const API_KEY = 'sk-12345';

// ❌ Hardcode credenciais
const password = 'admin123';

// ❌ console.log em produção
console.log('User data:', userData);

// ❌ Operações assincronas sem await
fetchData();  // Promise não aguardada

// ❌ Mudar dados críticos sem validação
await supabase.from('users').update({ role: 'admin' }).eq('id', userId);
```

### ✅ Sempre Fazer

```typescript
// ✅ Use variáveis de ambiente
const API_KEY = import.meta.env.VITE_API_KEY;

// ✅ Valide entrada do usuário
import { z } from 'zod';
const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
});

// ✅ Use RLS (Row Level Security)
supabase
  .from('products')
  .select('*')
  .eq('user_id', userId)  // RLS já filtra adicionar camada

// ✅ Error handling completo
try {
  const result = await fetchData();
  return result;
} catch (error) {
  console.error('Erro ao buscar dados:', error);
  toast.error('Erro ao carregar dados');
  throw error;
}

// ✅ Use tipos para segurança
function updateUser(id: string, data: UpdateUserInput): Promise<User> {
  // Garantidamente retorna User ou throws
}
```

### Performance

```typescript
// ✅ Memoize componentes caros
import { memo } from 'react';

const ExpensiveChart = memo(function Chart({ data }: Props) {
  return <BarChart data={data} />;
});

// ✅ Lazy load routes
const AdminPage = lazy(() => import('@/pages/AdminPage'));

// ✅ Use React Query para cache
useQuery({
  queryKey: ['products', userId],
  queryFn: () => getProducts(userId),
  staleTime: 5 * 60 * 1000, // 5 minutos
});

// ❌ Evitar - refetch desnecessário
const products = await getProducts();  // Toda renderização
```

---

## Recursos Úteis

- 📚 [Documentação TypeScript](https://www.typescriptlang.org/docs/)
- ⚛️ [React Best Practices](https://react.dev/)
- 🎨 [Tailwind CSS Docs](https://tailwindcss.com/docs)
- 🗄️ [Supabase Docs](https://supabase.com/docs)
- ✅ [Testing Library Docs](https://testing-library.com/)
- 📋 [Conventional Commits](https://www.conventionalcommits.org/)

---

## Suporte

- **Dúvidas?** Abra uma Discussion no GitHub
- **Bug encontrado?** Reporte uma Issue com reprodução
- **Sugestão?** Abra uma Issue com tag `enhancement`
- **Segurança?** Veja [SECURITY.md](../SECURITY.md)

---

**Obrigado por contribuir! 🙌**

Última atualização: 18/05/2026
