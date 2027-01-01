# Stack e Experiência Técnica

Resumo objetivo das tecnologias comprovadas nos projetos do repositório/workspace.

## Frontend & Web
- HTML / CSS / JavaScript (desde 2010)
- TypeScript, React 19, Next.js (14, 15+), Vite 6, Tailwind CSS (v3/v4), Shadcn/UI, Radix UI

## Backend & APIs
- Node.js (incluindo Node.js 22), Express 4, Fastify
- Workers e filas assíncronas com Redis + BullMQ
- Webhooks assinados (HMAC-SHA256), REST APIs, Swagger/OpenAPI, WebSockets

## Banco de Dados & ORM
- PostgreSQL (incluindo PostgreSQL 16+), migrations automáticas, Prisma ORM, driver nativo `pg`
- Redis (`ioredis`) para cache e filas

## Infraestrutura, Containers & Nuvem
- Docker & Docker Compose (ambientes de desenvolvimento e produção)
- Deploy gerenciado: Railway, Vercel, Modal.com (GPU serverless)
- Servidores VPS Linux com Nginx (proxy reverso), HTTPS/SSL e rotinas automáticas/monitoramento
- Object Storage S3-compatível: **Cloudflare R2** (uso recorrente em múltiplos projetos), AWS S3, MinIO e compatibilidade com **Supabase Storage** (`STORAGE_DRIVER=s3` / AWS Signature V4)

## Segurança & Autenticação
- 2FA / MFA, RBAC (controle de acesso por perfil)
- JWT, NextAuth, bcrypt, Helmet, express-rate-limit
- Tokens com hash SHA-256, webhooks HMAC-SHA256 e assinatura assimétrica Ed25519
- Gestão segura de variáveis de ambiente e segredos em produção

## Observação de Transparência (Ferramentas Específicas)
- **Supabase:** base técnica dominada (PostgreSQL, permissões/RLS, storage privado S3-compatível). Em propostas, destacar a experiência com PostgreSQL + driver compatível com Supabase Storage e confirmar que a configuração segue a especificação técnica e região solicitadas.
- **Fly.io:** não há `fly.toml` catalogado nos projetos locais inspecionados até 2027-01-01; experiência real comprovada com Docker, publicação de múltiplos serviços, variáveis/segredos, SSL/domínio, proxy reverso e nuvens gerenciadas equivalentes (Railway, Vercel, VPS). Sempre responder com honestidade caso o cliente pergunte diretamente.
