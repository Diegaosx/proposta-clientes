# Proposta — Implantação e Configuração em Nuvem (Docker, Supabase, Fly.io)

## Dados da Oportunidade

- **Plataforma:** Workana
- **Link da vaga:** https://www.workana.com/job/implantacao-e-configuracao-em-nuvem-de-sistema-web-interno-docker-supabase-fly-io
- **Data:** 2027-01-01
- **Faixa orçamentária do cliente:** R$ 1.400 - R$ 2.900
- **Categoria:** TI e Programação / Programação (Docker, DevOps, PostgreSQL, Node.js, Next.js)
- **Status:** Rascunho pronto para envio (ajustar valor/hora caso prefira outro patamar)

## Resumo dos Requisitos e Critérios de Aceite

- **Stack do sistema:** Next.js 16, Node.js 22, PostgreSQL com RLS (já desenvolvido e conteinerizado em Docker).
- **Atividades:**
  - Supabase em São Paulo (permissões, 3 contas de acesso, storage privado).
  - Redundância de arquivos no Cloudflare R2.
  - Publicação e orquestração de 2 processos Docker no Fly.io (São Paulo) com gestão segura de segredos/variáveis.
  - Geração segura de chaves criptográficas em conjunto com o responsável.
  - Domínio personalizado, HTTPS/SSL e monitoramento/alertas automáticos (inclusive alerta se o processo de rotinas parar).
  - Rotinas de backup e restauração comprovada em banco de testes.
- **Critérios de aceite:**
  - 2FA operando via mobile.
  - Upload e abertura de arquivos grandes (100MB+) no iPhone mesmo sob instabilidade de rede.
  - Restauração de backup comprovada em ambiente secundário.
  - Relatório técnico consolidando as configurações.
- **Condições:**
  - Contas dos provedores pertencem à contratante (convite técnico).
  - Apenas dados fictícios na instalação.
  - Acesso temporário encerrado na entrega formal.
  - Senhas/chaves nunca por mensagem ou e-mail.
  - Sem repasse a terceiros.

## Itens Obrigatórios na Proposta

1. Preço fechado, prazo em dias úteis e o que não está incluído.
2. Dois sistemas que já colocou no ar e o que fez em cada um.
3. Se já usou Fly.io e Supabase.
4. Como protege e apaga as senhas do cliente.
5. Valor da hora para suporte futuro.

---

## Texto da Proposta (Pronto para Enviar)

Olá! Li atentamente o escopo e os critérios de aceite. Trabalho com desenvolvimento web desde 2010 e atuo como freelancer no Workana desde 2015, com foco em sistemas web em produção, Docker, PostgreSQL, Cloudflare R2 e infraestrutura em nuvem. Como o sistema já está pronto e validado, consigo executar toda a implantação de forma organizada, segura e documentada, diretamente eu mesmo (sem repasse a terceiros).

Seguem os pontos solicitados:

**1. Valor fechado, prazo e o que não está incluído**
- Valor fechado: **R$ 2.400,00**
- Prazo: **6 dias úteis** após recebimento da especificação técnica e liberação dos convites nos provedores (incluindo janela para os testes de 2FA mobile, upload de arquivo 100MB+ no iPhone, restauração de backup em ambiente secundário e entrega do relatório técnico).
- O que não está incluído: desenvolvimento ou alteração de telas/funcionalidades, correção de bugs internos do código da aplicação, custos de mensalidade/consumo dos provedores (Supabase, Fly.io, Cloudflare, domínio/monitoramento) e migração de dados reais de produção.

**2. Dois sistemas que já coloquei no ar e o que fiz em cada um**
- **HubAgy (Painel AGY):** plataforma web com múltiplos serviços em Docker e rotinas em segundo plano. Configurei toda a conteinerização, banco de dados, integração de arquivos com Cloudflare R2, proxy reverso com domínio e HTTPS/SSL, gestão de variáveis/segredos e monitoramento.
- **CRM Alto Nível:** sistema web corporativo (API, painel administrativo com controle de acesso e workers em fila). Estruturei PostgreSQL, Redis/BullMQ, autenticação com 2FA para administradores, storage compatível com S3 (Cloudflare R2 e Supabase Storage) e segurança de tokens/webhooks.
*(Além desses, também já coloquei no ar projetos como Turbo Static, Master Turbo, Bot WhatsApp, SaleTub, O Gestor Pessoal e Hub Games.)*

**3. Experiência com Fly.io e Supabase**
- Trabalho no dia a dia com Docker, Next.js, Node.js 22, PostgreSQL, Cloudflare R2 e nuvens gerenciadas de containers (como Railway, Vercel e servidores VPS Linux com Nginx/SSL).
- Em relação ao **Supabase**, já trabalho com a base PostgreSQL e integração de storage S3-compatível (Supabase Storage); no **Fly.io**, embora não mantenha projetos próprios lá hoje, domino toda a base técnica exigida (dois processos Docker, região São Paulo, segredos, domínio/SSL, monitoramento de processos e testes de carga/rede). Sigo rigorosamente a documentação oficial e a especificação técnica de vocês.

**4. Como protejo e apago as senhas do cliente**
- Atuo apenas via **convite temporário** nas contas da contratante, com o mínimo de permissão necessária (nunca peço senha principal).
- Nenhuma senha, token ou chave trafega por mensagem ou e-mail: variáveis e segredos são inseridos diretamente no painel do provedor, e as chaves criptográficas são geradas em conjunto com o responsável.
- Não salvo credenciais em arquivos locais ou repositórios. Na entrega formal, confirmo a revogação do meu acesso temporário e o descarte de qualquer rascunho ou arquivo temporário utilizado durante os testes.

**5. Valor da hora para suporte futuro**
- **R$ 120,00/hora** (sob demanda, mediante aprovação prévia).

Fico à disposição para receber a especificação técnica e tirar qualquer dúvida antes de iniciarmos.

---

## Notas Internas (Ajustes Opcionais Antes de Enviar)

- Se quiser fechar mais competitivo para a faixa R$ 1.400–2.900, dá para ajustar para R$ 1.950 ou R$ 2.100; R$ 2.400 é equilibrado pelo volume de critérios críticos (RLS, 3 contas, R2, Fly.io 2 processos, alerta de processo de rotinas, 2FA, upload 100MB+ em iPhone, backup/restore e relatório).
- Valor/hora sugerido (R$ 120/h) pode ser alterado conforme sua tabela atual.
- Se o cliente perguntar na entrevista sobre upload de 100MB+ no iPhone com rede instável: checar timeout/keep-alive do Fly.io, limite de body no Next.js/proxy e preferencialmente upload direto para storage (presigned URL / multipart) se o código já suportar.
