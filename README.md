# Nexora Blogs 🚀

A premium full-stack blogging platform built with Next.js 15, TypeScript, Prisma, and a futuristic UI.

## 🌐 Live Demo
- Homepage: http://localhost:3000
- Demo login: `demo@nexora.blog` / `User@123456`
- Admin login: `admin@nexora.blog` / `Admin@123456`

---

## 🛠 Tech Stack

- **Frontend**: Next.js 15, TypeScript, Tailwind CSS, Framer Motion
- **UI**: ShadCN UI (Base UI), Lucide Icons
- **Backend**: Next.js API Routes
- **Database**: SQLite (dev) / PostgreSQL (production)
- **ORM**: Prisma 5
- **Auth**: NextAuth v5 (credentials + OAuth)

---

## 🚀 Quick Start (Local)

```bash
# 1. Install dependencies
npm install

# 2. Set up database
npm run db:push

# 3. Seed demo data
npm run db:seed

# 4. Start dev server
npm run dev
```

Open http://localhost:3000

---

## 🌍 Deploy to Vercel (Free)

### Step 1 — Get a free PostgreSQL database

**Option A: Supabase (recommended)**
1. Go to https://supabase.com → New project
2. Settings → Database → Copy "Connection string (URI)"
3. Replace `[YOUR-PASSWORD]` with your DB password

**Option B: Neon (serverless)**
1. Go to https://neon.tech → New project
2. Copy the connection string

### Step 2 — Deploy to Vercel

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Follow prompts, then set environment variables:
vercel env add DATABASE_URL
vercel env add NEXTAUTH_SECRET
vercel env add NEXTAUTH_URL
```

Or deploy via GitHub:
1. Push to GitHub: `git init && git add . && git commit -m "Initial commit" && git push`
2. Go to https://vercel.com/new → Import your repo
3. Add environment variables (see `.env.production.example`)
4. Deploy!

### Step 3 — Run migrations on production

```bash
# After deploying, run:
vercel env pull .env.local
npx prisma migrate deploy
npx tsx prisma/seed.ts
```

---

## 🔐 OAuth Setup (Optional)

### Google OAuth
1. Go to https://console.cloud.google.com/apis/credentials
2. Create OAuth 2.0 Client ID
3. Authorized redirect URI: `https://your-domain.vercel.app/api/auth/callback/google`
4. Add `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` to env

### GitHub OAuth
1. Go to https://github.com/settings/developers → New OAuth App
2. Callback URL: `https://your-domain.vercel.app/api/auth/callback/github`
3. Add `GITHUB_CLIENT_ID` and `GITHUB_CLIENT_SECRET` to env

---

## 📁 Project Structure

```
nexora-blogs/
├── prisma/
│   ├── schema.prisma      # Database schema
│   └── seed.ts            # Demo data seeder
├── src/
│   ├── app/
│   │   ├── (main)/        # Public pages (home, blog, profile)
│   │   ├── (dashboard)/   # Protected dashboard pages
│   │   ├── api/           # API routes
│   │   └── auth/          # Auth pages
│   ├── components/
│   │   ├── blog/          # Blog components
│   │   ├── dashboard/     # Dashboard components
│   │   ├── home/          # Landing page sections
│   │   ├── layout/        # Navbar, Footer
│   │   ├── profile/       # Profile components
│   │   ├── providers/     # Context providers
│   │   └── ui/            # ShadCN UI components
│   ├── lib/
│   │   ├── auth.ts        # NextAuth config
│   │   ├── prisma.ts      # Prisma client
│   │   ├── utils.ts       # Utilities
│   │   └── validations.ts # Zod schemas
│   └── types/             # TypeScript types
└── public/                # Static assets
```

---

## 🔑 Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `NEXTAUTH_SECRET` | ✅ | Random 32+ char secret |
| `NEXTAUTH_URL` | ✅ | Your app URL |
| `GOOGLE_CLIENT_ID` | Optional | Google OAuth |
| `GOOGLE_CLIENT_SECRET` | Optional | Google OAuth |
| `GITHUB_CLIENT_ID` | Optional | GitHub OAuth |
| `GITHUB_CLIENT_SECRET` | Optional | GitHub OAuth |
"# BlogVerse" 
"# BlogVerse" 
