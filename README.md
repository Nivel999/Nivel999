# Olá, eu sou Davi Oliveira 👋

Desenvolvedor full stack em Brasília-DF e estudante de Ciência da Computação no UniCEUB. Construo produtos de ponta a ponta (banco, regra de negócio, interface, testes e deploy) e, cada vez mais, sistemas com **IA aplicada e agentes**.

- 🛠️ Meu principal projeto: desenvolvedor full stack do **[Vagaluz](https://vagaluz.app)** na LunicoDev, um SaaS de agendamento online para qualquer negócio que trabalha com horário marcado.
- 💼 Estagiário de dados na **Topocart**: OCR e análise de documentos de imóveis com LLM local, PostgreSQL e monitoramento.
- 🤖 Nos projetos pessoais: agentes com Claude, servidores MCP, automação de conteúdo e apps mobile.

## 🚀 Projetos em destaque

> A maioria é privada (código de produto, de cliente ou da empresa). Posso mostrar numa conversa.

### Trabalho

- **[Vagaluz](https://vagaluz.app)** (ex-Agendinha) · *LunicoDev* · **projeto principal** — SaaS de agendamento online para qualquer negócio que trabalha com horário marcado (o salão de beleza é o primeiro caso de uso), com app do cliente, painel do gestor, Pix e cartão (Mercado Pago), confirmação e atendente com IA no WhatsApp e nota fiscal. Next.js 16 + Supabase, regra de negócio em PL/pgSQL com RLS e pg_cron, 158 migrations, deploy em Cloudflare Workers e 176 arquivos de teste (banco, front e E2E com Playwright em desktop, Android e iPhone).
- **OCR-LLM** · *Topocart* — lê matrículas de imóveis e memoriais do INCRA/SIGEF e entrega os dados estruturados, cada um com a página de onde saiu. OCR com PaddleOCR + ONNX Runtime (~7× mais rápido que o motor padrão, com GPU), análise com LLM local (Ollama/Qwen3) para manter os dados pessoais na empresa (LGPD), regras que seguem a cadeia de atos da matrícula, coordenadas em UTM, nota de confiabilidade e worker PostgreSQL. Python.

### Produtos próprios

- **[TapLead](https://taplead.app)** — links dinâmicos para placas com NFC e QR Code: o dono troca o destino de uma placa já impressa a qualquer hora. Next.js e Worker de redirecionamento no Cloudflare + Supabase. Tem também um PWA de prospecção que busca leads no mapa (Google Places) e exporta para Excel.
- **SendSocial** — app Android (Expo/React Native) que agenda posts do Instagram; quem publica é o servidor (Supabase Edge Functions + agendador). Testes pgTAP e CI no GitHub Actions.
- **Claquete** (Fábrica de Vídeos) — um pedido em conversa vira um Reel pronto: roteiro, narração (TTS), legenda palavra por palavra, animação 2D/3D renderizada no navegador (three.js + ffmpeg) e agendamento no SendSocial. Conduzida por agente (Claude Code) com aprovação humana. TypeScript + Python.

### IA e automação

- **[postgres-mcp-readonly](https://github.com/Nivel999/postgres-mcp-readonly)** · *público* — servidor MCP para agentes consultarem vários PostgreSQL só para leitura: filtro de consultas, transação `READ ONLY`, timeout e limite de linhas. TypeScript.
- **Chat Bots WhatsApp** — base reutilizável de chatbots com Claude; vertical de advocacia com triagem, consulta ao DataJud (CNJ) e mascaramento de dados (LGPD). FastAPI + React.
- **Sabatina** — plugin do Claude Code que mede o que você sabe e gera um manual de estudos no Notion, com memória de longo prazo.
- **Integrador de Documentação de APIs** — CLI: Postman → JSON / Google Sheets / XLSX / PostgreSQL.

### Mobile

- **Edificheck** — app de inspeção predial em Flutter + Supabase: projetos, ambientes, problemas com fotos, matriz GUT e relatório em PDF, em português, inglês e espanhol.

### Públicos e acadêmicos

[postgres-mcp-readonly](https://github.com/Nivel999/postgres-mcp-readonly) · [OCR-de-PDF](https://github.com/Nivel999/OCR-de-PDF) · [Busca-CEP](https://github.com/Nivel999/Busca-CEP) · [flappy-bird-c](https://github.com/Nivel999/flappy-bird-c) · [tasktracker-projeto](academicos/Bootcamp/tasktracker-projeto)

Neste repositório também estão meus [projetos acadêmicos](academicos) (Java, interfaces web, bootcamp) e [estudos pessoais](pessoal).

## 🌐 Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/davi-oliveira-silva-48b8501a3/)
[![Email](https://img.shields.io/badge/Email-D14836?logo=gmail&logoColor=white)](mailto:davioliveira1737@gmail.com)

## 💻 Tecnologias

### Linguagens

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL%20%2F%20PL%2FpgSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?style=for-the-badge&logo=css&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

### Frameworks e bibliotecas

![Next.js](https://img.shields.io/badge/Next.js-black?style=for-the-badge&logo=next.js&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-000000?style=for-the-badge&logo=shadcnui&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix_UI-161618?style=for-the-badge&logo=radixui&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![React Hook Form](https://img.shields.io/badge/React_Hook_Form-EC5990?style=for-the-badge&logo=reacthookform&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=for-the-badge&logo=zod&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=for-the-badge&logo=vitest&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-000000?style=for-the-badge&logo=threedotjs&logoColor=white)

### Plataformas e serviços em nuvem

![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Neon](https://img.shields.io/badge/Neon-00E599?style=for-the-badge&logo=neon&logoColor=black)
![Cloudflare Workers](https://img.shields.io/badge/Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white)
![Cloudflare Turnstile](https://img.shields.io/badge/Cloudflare_Turnstile-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)

### Bancos de dados

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![pg_cron](https://img.shields.io/badge/pg__cron-336791?style=for-the-badge&logo=postgresql&logoColor=white)

### Ferramentas

![Git](https://img.shields.io/badge/Git-F05033?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?style=for-the-badge&logo=notion&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=for-the-badge&logo=claude&logoColor=white)

## 📊 Estatísticas do GitHub

![Estatísticas do GitHub](https://github-readme-stats.shion.dev/api?username=Nivel999&theme=dark&show_icons=true)

![Sequência de contribuições](https://streak-stats.demolab.com?user=Nivel999&theme=dark)

![Linguagens mais utilizadas](https://github-readme-stats.shion.dev/api/top-langs/?username=Nivel999&theme=dark&layout=compact&exclude_repo=Nivel999&hide=html,css)
---

![Visualizações do perfil](https://komarev.com/ghpvc/?username=Nivel999&color=0e75b6&label=Visualiza%C3%A7%C3%B5es)
