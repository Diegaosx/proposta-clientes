# Portfólio de Projetos

Catálogo dos projetos reais do ecossistema para consulta rápida na hora de montar propostas. Por padrão, **não enviar links** na primeira mensagem — apenas citar o nome e o que foi feito.

## Projetos Principais (Destaques Citáveis)

| Projeto | Repositório de referência | O que é | Destaques técnicos relevantes para propostas |
| :--- | :--- | :--- | :--- |
| **HubAgy (Painel AGY)** | `painel-agy` | Painel de controle, automação 24/7 e execução de rotinas/agentes em nuvem multi-tenant. | Docker, Docker Compose, Node.js, Next.js, workers/rotinas em segundo plano, Cloudflare R2, proxy reverso, SSL/HTTPS, monitoramento, gestão de segredos e autenticação. |
| **CRM Alto Nível (Kore Base)** | `crm-alto-nivel` / `Kore-Base` | Fundação corporativa full-stack (monorepo) com Web pública, Painel Admin (RBAC), Core API e Workers. | TypeScript, Express, React 19, Vite 6, Tailwind 4, PostgreSQL 16+ com auto-migrations, Redis + BullMQ, 2FA/MFA para admin, tokens SHA-256, driver S3-compatível (Cloudflare R2, AWS S3, MinIO e Supabase Storage), webhooks HMAC-SHA256. |
| **Turbo Static** | `Turbo-Static` | Dashboard universal multi-tenant para gestão de sites com geração e publicação estática. | Node.js 22, Express, PostgreSQL, Redis opcional, React 19, TypeScript, JWT, bcrypt, Helmet, rate limit, Cloudflare R2 / S3, Docker, deploy em nuvem (Railway). |
| **Master Turbo (Turbo CMS Master)** | `Turbo-CMS-Master` / `Turbo-CMS` / `TURBO-ALPHA` | Painel mestre multi-site para orquestração, monitoramento em tempo real, SSO e provisionamento de instâncias CMS. | Docker, PostgreSQL, Redis, Cloudflare R2/S3, JWT/bcrypt, Helmet, autoridade criptográfica assimétrica Ed25519 (no Turbo Alpha), deploy gerenciado e VPS. |
| **Bot WhatsApp** | `saas-whatsapp` / `turbo-whatsapp-api` | SaaS de gestão de bots de WhatsApp com conexão via QR Code, chat em tempo real, transcrição de áudio e base de conhecimento + API de mensageria. | Next.js 14 (App Router), TypeScript, PostgreSQL (Prisma ORM), NextAuth, Evolution API v2, Redis/BullMQ, S3/R2, Docker e Docker Compose. |
| **Jesus Pizza Fahrer (Suíça)** | `jesus-pizza-fahrer` | Operação de pedidos para pizzaria/delivery na Suíça integrada ao WhatsApp (`https://jesuspizzafahrer.ch/`). | Fluxo real de pedidos pelo WhatsApp integrado ao `saas-whatsapp` e ao motor de IA **HubAgy** para atendimento inteligente. |
| **SaleTub (SaleTub AI)** | `saletub-ai` | Orquestrador de IA assíncrono com fila, workers GPU serverless e retorno via webhooks. | Fastify, TypeScript, Redis/BullMQ, Zod, Cloudflare R2 / S3 com URLs pré-assinadas, Docker e Docker Compose. |
| **Hub Games** | `Hub-Games` | Plataforma de jogos com emulação no navegador e camada de Cloud Gaming sob demanda em GPU. | Docker Compose, Nginx, SSL/WSS, Cloudflare R2, GPU serverless (Modal.com), testes automatizados de configuração Docker e Nginx. |
| **O Gestor Pessoal** | *(nome informado pelo usuário — confirmar repositório específico se necessário)* | Sistema de gestão pessoal. | Complementar detalhes técnicos e funcionalidades específicas quando revisar este catálogo. |

## Outros Projetos no GitHub / Workspace

| Projeto | Repositório | Resumo rápido |
| :--- | :--- | :--- |
| **PlimPlay** | `plimplay` | SaaS de player de vídeo para VSL com Cloudflare Stream/R2, Docker e Compose de produção. |
| **Radar Milhas** | `radar-milhas` | Motor de monitoramento histórico e detecção de tarifas com Fastify, PostgreSQL/Prisma, Playwright, Docker. |
| **Dora v2** | `Dora-v2` | Plataforma SaaS multi-tenant de operação, CRM e conteúdo (Next.js 15, React 19, PostgreSQL). |
| **Reserva de Camarote (CamaroteOS)** | `Reserva-de-Camarote` | Gestão multi-camarote de reservas, Kanban e rateio financeiro (React 19, Express, PostgreSQL, R2). |
| **SMS Rápido / Dashboard SMS** | `SMS-Rapido-V2` / `dashboard-sms-rapido` | Plataforma para gerenciamento de números virtuais e verificação SMS (deploy em Vercel/nuvem). |
| **AGY Browser** | `AGY-Browser` | Extensão Chrome Manifest V3 integrada ao Painel AGY com ponte MCP. |
| **Central API** | `central-api` | Hub de integrações com Express, Prisma, Redis, JWT e Swagger. |
| **Smart Trader Cowork** | `smart-trader-cowork` | Sistema híbrido autônomo de monitoramento e trading quantitativo. |
| **Sistema Vídeos Shopee** | `sistema-videos-shopee` | Sistema de upscale de vídeos com IA, dashboard e API REST. |

## Nota de Manutenção

Sempre que um novo projeto entrar em produção ou o usuário informar detalhes extras (como os detalhes de **O Gestor Pessoal** ou uso novo de **Fly.io**/**Supabase**), atualizar esta tabela.
