# VAMOsite

Site público e área logada da [VAMO](https://github.com/diegoartursc/VAMO) — plataforma de viagens que conecta viajantes a criadores independentes de roteiros.

Este repositório é o **frontend web** da VAMO, com experiência estilo Airbnb:
- Landing pública e marketplace
- Área do usuário (`/perfil`) com cards de Favoritos, Compras e Modo Criador
- Workspace de criação de roteiros (`/dashboard`)

> O **painel administrativo** vive em [`adminVAMO`](https://github.com/diegoartursc/adminVAMO).
> O **backend (API + banco)** e o **app mobile** vivem em [`VAMO`](https://github.com/diegoartursc/VAMO).

---

## Stack

- Next.js 16 (App Router, Turbopack)
- React 19
- TypeScript
- Lucide React (ícones)

---

## Rodando local

### Pré-requisitos
- Node 20+
- Backend VAMO rodando em `http://localhost:3333` (clone [diegoartursc/VAMO](https://github.com/diegoartursc/VAMO) e `npm run dev:backend`)

### Setup
```bash
npm install
cp .env.example .env.local
npm run dev                      # http://localhost:3000
```

### Build
```bash
npm run build
npm start
```

### Lint
```bash
npm run lint
```

---

## Variáveis de ambiente

Veja `.env.example`. Em dev:

```env
NEXT_PUBLIC_API_URL=http://localhost:3333/api
```

---

## Estrutura

```
src/app/
  page.tsx            # Home pública (Airbnb-style hero)
  login/              # Login
  cadastro/           # Cadastro de criador
  perfil/             # Área do usuário (avatar dropdown)
    favoritos/
    compras/
    virar-criador/
  dashboard/          # Workspace do criador
    roteiros/
    vendas/
    comentarios/
    configuracoes/
    roteiro/[id]/     # Editor de roteiro
  criadores/          # Lista pública de criadores
  criador/            # Legacy redirects → /dashboard
  agencia/            # Legacy
  privacidade/
  termos/
src/components/
  GlobalHeader.tsx    # Top nav Airbnb-style + avatar dropdown
  HeroSection.tsx
src/lib/
  auth.ts             # Sessão + getCurrentUser() multi-role
public/               # Assets
```

---

## Modelo de auth

- Login: `POST /api/auth/traveler/login`
- Token em `localStorage.vamo_access_token`
- Sessão local em `vamo_traveler_session` com `creatorId`, `role`
- `getCurrentUser()` retorna usuário com `roles: ('TRAVELER' | 'CREATOR' | 'ADMIN')[]`

---

## Dependência da API VAMO

Este projeto **não tem backend próprio**. Roda contra a API do repo [`VAMO`](https://github.com/diegoartursc/VAMO):

```bash
# Em outro terminal, no repo VAMO:
npm run dev:backend
```

---

## Branding

- Coral Airbnb-style: `#FF385C`
- Gradiente accent: `#FF5A5F → #FF385C`

---

## Status

Inicializado em 2026-05-20 a partir de `diegoartursc/VAMO @ chore/sync-current-vamo-state` (`apps/site/`), com `/admin/*` e `/dashboard/admin/*` removidos (em [`adminVAMO`](https://github.com/diegoartursc/adminVAMO)).
