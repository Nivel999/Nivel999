<div align="center">

<img src="./assets/header.png" width="100%" alt="davi@nivel999: whoami · Davi Oliveira Silva, dev full stack" />

Desenvolvedor **full stack** em Brasília-DF e estudante de Ciência da Computação no UniCEUB.<br/>
Construo produtos de ponta a ponta (banco, regra de negócio, interface, testes e deploy) e sistemas com **IA aplicada e agentes**.

<a href="https://www.linkedin.com/in/davi-oliveira-silva-48b8501a3/"><img src="https://img.shields.io/badge/LinkedIn-161b22?style=flat-square&logo=linkedin&logoColor=79c0ff" alt="LinkedIn" /></a>
<a href="mailto:davioliveira1737@gmail.com"><img src="https://img.shields.io/badge/Email-161b22?style=flat-square&logo=gmail&logoColor=ff7b72" alt="Email" /></a>
<a href="https://vagaluz.app"><img src="https://img.shields.io/badge/vagaluz.app-161b22?style=flat-square&logo=googlecalendar&logoColor=ffc23d" alt="vagaluz.app" /></a>
<img src="https://komarev.com/ghpvc/?username=Nivel999&style=flat-square&color=c6f432&label=visitas" alt="Visitas ao perfil" />

</div>

<br />

<table>
<tr>
<td width="33%" valign="top">

#### 🛠️ Produto full stack
Do banco ao deploy: PostgreSQL com a regra de negócio em PL/pgSQL e RLS, Next.js e React, testes de ponta a ponta e deploy no Cloudflare.

</td>
<td width="33%" valign="top">

#### 🤖 Agentes de IA
Agentes com Claude em produção: tool use, RAG, MCP, sistemas multiagente, prompt caching e avaliação (evals) com LLM-as-a-judge.

</td>
<td width="33%" valign="top">

#### 📄 Dados e documentos
OCR + LLM local para ler documentos com evidência por página, pipelines em Python e monitoramento de PostgreSQL.

</td>
</tr>
</table>

### `$ cat ./principal-projeto`

> **[Vagaluz](https://vagaluz.app)** (ex-Agendinha) · *LunicoDev* · desenvolvedor full stack desde 01/2026
>
> SaaS de agendamento online para qualquer negócio que trabalha com horário marcado (o salão de beleza é o primeiro caso de uso): app do cliente, painel do gestor, Pix e cartão (Mercado Pago), confirmação e **atendente com IA no WhatsApp** e nota fiscal.
>
> `Next.js 16` `Supabase` `PL/pgSQL + RLS + pg_cron` `158 migrations` `Cloudflare Workers` `176 arquivos de teste` `Playwright em desktop, Android e iPhone`

### `$ ls ./projetos`

| Projeto | O que é | Stack |
|---|---|---|
| **OCR-LLM** · *Topocart* | Lê matrículas de imóveis e memoriais do INCRA/SIGEF e entrega os dados com a página de onde cada um saiu. LLM local para os dados pessoais não saírem da empresa (LGPD). | Python · PaddleOCR · Ollama |
| **Claquete** | Fábrica de vídeos curtos: um pedido em conversa vira um Reel pronto, com narração, legenda palavra por palavra e animação 2D/3D. Duas aprovações humanas. | TypeScript · three.js · FFmpeg |
| **Sabatina** | Plugin do Claude Code que mede o que você sabe e gera um manual de estudos no Notion, com memória de longo prazo. | Python · Claude Code · MCP |
| [**postgres-mcp-readonly**](https://github.com/Nivel999/postgres-mcp-readonly) | Servidor MCP open source para agentes consultarem vários PostgreSQL só para leitura, com três travas de segurança. | TypeScript · MCP |
| [**TapLead**](https://taplead.app) | Links dinâmicos para placas com NFC e QR Code: o dono troca o destino de uma placa já impressa. Inclui um PWA de prospecção. | Next.js · Cloudflare · Supabase |
| **SendSocial** | App Android que agenda posts do Instagram; quem publica é o servidor. | Expo · Edge Functions · pgTAP |
| **Chat Bots WhatsApp** | Base de chatbots com Claude; vertical de advocacia com consulta ao DataJud e mascaramento de dados (LGPD). | FastAPI · React |
| **Edificheck** | App de inspeção predial: problemas com fotos, matriz GUT e relatório em PDF, em 3 idiomas. | Flutter · Supabase |
| **Integrador de Documentação de APIs** | CLI: Postman → JSON, Google Sheets, XLSX e PostgreSQL. | TypeScript |

<sub>A maioria é privada (código de produto, de cliente ou da empresa). Posso mostrar numa conversa. Públicos: [postgres-mcp-readonly](https://github.com/Nivel999/postgres-mcp-readonly) · [OCR-de-PDF](https://github.com/Nivel999/OCR-de-PDF) · [Busca-CEP](https://github.com/Nivel999/Busca-CEP) · [flappy-bird-c](https://github.com/Nivel999/flappy-bird-c) · [projetos acadêmicos](academicos) · [estudos pessoais](pessoal)</sub>

### `$ stack`

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,python,java,c,dart&theme=dark" alt="Linguagens" /><br/>
  <img src="https://skillicons.dev/icons?i=nextjs,react,tailwind,nodejs,deno,fastapi,flutter,threejs&theme=dark" alt="Frameworks" /><br/>
  <img src="https://skillicons.dev/icons?i=postgres,supabase,mysql,cloudflare,vercel,firebase&theme=dark" alt="Banco e nuvem" /><br/>
  <img src="https://skillicons.dev/icons?i=docker,linux,githubactions,git,vitest,figma,notion&theme=dark" alt="Ferramentas" />
</p>

<p>
  <img src="https://img.shields.io/badge/Claude_API-161b22?style=flat-square&logo=anthropic&logoColor=d2a8ff" alt="Claude API" />
  <img src="https://img.shields.io/badge/Claude_Code-161b22?style=flat-square&logo=claude&logoColor=d2a8ff" alt="Claude Code" />
  <img src="https://img.shields.io/badge/MCP-161b22?style=flat-square&logo=modelcontextprotocol&logoColor=d2a8ff" alt="MCP" />
  <img src="https://img.shields.io/badge/Ollama-161b22?style=flat-square&logo=ollama&logoColor=d2a8ff" alt="Ollama" />
  <img src="https://img.shields.io/badge/Playwright-161b22?style=flat-square&logo=playwright&logoColor=7ee787" alt="Playwright" />
  <img src="https://img.shields.io/badge/pg__cron_·_pgTAP-161b22?style=flat-square&logo=postgresql&logoColor=79c0ff" alt="pg_cron e pgTAP" />
  <img src="https://img.shields.io/badge/Grafana-161b22?style=flat-square&logo=grafana&logoColor=ffa657" alt="Grafana" />
  <img src="https://img.shields.io/badge/Jenkins-161b22?style=flat-square&logo=jenkins&logoColor=ffa657" alt="Jenkins" />
  <img src="https://img.shields.io/badge/Power_BI-161b22?style=flat-square&logo=powerbi&logoColor=f2c811" alt="Power BI" />
</p>

### `$ git log --stats`

<p>
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Nivel999&theme=github_dark&show_icons=true&hide_border=true&bg_color=0d1117&title_color=c6f432&icon_color=c6f432&disable_animations=true&hide_rank=true&custom_title=Davi%20no%20GitHub" alt="Estatísticas do GitHub" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nivel999&custom_title=Linguagens%20mais%20usadas&theme=github_dark&layout=compact&hide_border=true&bg_color=0d1117&title_color=c6f432&exclude_repo=Nivel999&hide=html,css&disable_animations=true" alt="Linguagens mais usadas" />
</p>

<img src="https://streak-stats.demolab.com?user=Nivel999&theme=github-dark-blue&hide_border=true&background=0d1117&ring=c6f432&fire=c6f432&currStreakLabel=c6f432&currStreakNum=e6edf3&sideNums=e6edf3&sideLabels=8b949e&dates=8b949e&stroke=30363d&disable_animations=true" alt="Sequência de contribuições" />

<br />

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Nivel999/Nivel999/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Nivel999/Nivel999/output/github-snake.svg" />
  <img alt="A cobrinha comendo o gráfico de contribuições" src="https://raw.githubusercontent.com/Nivel999/Nivel999/output/github-snake.svg" />
</picture>
</div>
