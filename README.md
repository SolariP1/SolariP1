<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0D1117,55:1E1B4B,100:0E7490&height=220&section=header&text=Lucas%20Almeida%20Santos&fontSize=44&fontColor=FFFFFF&fontAlignY=42&desc=Desenvolvedor%20Full%20Stack%20%C2%B7%20Goi%C3%A2nia%2FGO%20%C2%B7%20remoto&descSize=17&descAlignY=62" width="100%" alt="Lucas Almeida Santos" />

```console
$ whoami
lucas — desenvolvedor full stack. Construo produto web completo:
interface, API, banco de dados, pagamento e deploy.

$ ls ~/producao
lojinha/        loja virtual com Pix, cartão parcelado e frete por CEP
alinharsaude/   site de clínica de fisioterapia
simulador/      precificação para freelancers
ofertas/        plataforma multi-tenant com publicação automática

$ cat principios.txt
1. Software bom é software em uso.
2. Banco bem modelado antes de tela bonita.
3. Se só funciona na minha máquina, não funciona.
```

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/lucas-almeida-santos/)
[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-111827?style=flat-square&logo=vercel&logoColor=white)](https://lucas-almeida-portfolio.pages.dev/)
[![E-mail](https://img.shields.io/badge/almeida091123%40gmail.com-B91C1C?style=flat-square&logo=gmail&logoColor=white)](mailto:almeida091123@gmail.com)
[![Instagram](https://img.shields.io/badge/@lucas__arume-831843?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/lucas_arume/)

</div>

---

### `01` — Produto no ar, não protótipo

<table>
<tr>
<td width="50%" valign="top">

**[Lojinha](https://lojinha-feeh.vercel.app/)** — loja virtual própria

Checkout sem cadastro, Pix com QR Code e copia e cola, cartão parcelado via Asaas, frete calculado pelo CEP, acompanhamento de pedido sem login e painel do dono.

`Next.js` `Supabase` `Asaas` `Melhor Envio` `Vercel`

</td>
<td width="50%" valign="top">

**Plataforma de ofertas** — multi-tenant

Coleta de produtos, painel administrativo e publicação automática em WhatsApp e Telegram, orquestrada em Docker numa VPS Linux.

`Python` `FastAPI` `PostgreSQL` `Redis` `n8n` `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**Salgaderia Web** — gestão completa

Vendas, estoque, despesas e relatórios para uma salgaderia. Projeto Integrador com modelagem de banco, perfis de acesso e plano de backup/recuperação.

`Java` `Spring Boot` `React` `TypeScript` `MySQL`

</td>
<td width="50%" valign="top">

**[AlinharSaude](https://alinharsaude.com.br)** + **[Simulador Freela](https://lucas-almeida-portfolio.pages.dev/)**

Site institucional de clínica de fisioterapia e calculadora de precificação para freelancers — os dois em uso real.

`React` `TypeScript` `Vite` `Tailwind`

</td>
</tr>
</table>

### `02` — Como um sistema meu é montado

```mermaid
flowchart LR
    A[Cliente] -->|HTTPS| B[React + TypeScript]
    B -->|REST| C[FastAPI · Spring Boot · Node]
    C --> D[(PostgreSQL / MySQL)]
    C --> E[Redis]
    C --> F[Pix e cartão]
    C --> G[n8n · webhooks]
    H[GitHub Actions] --> I[Docker] --> J[VPS Linux · Caddy]
    C -.-> J
```

<details>
<summary><b>Decisões que eu defendo numa code review</b></summary>

<br/>

- Regra de negócio no back-end e no banco — validação só no front é bug esperando acontecer.
- Contrato de API explícito, com validação na borda e erro previsível para quem consome.
- Migração de banco versionada e reversível; nada de alterar produção na mão.
- Deploy repetível com CI. Rollback tem que ser um comando, não um mutirão.
- Log e healthcheck antes de feature nova: primeiro eu enxergo, depois eu expando.

</details>

### `03` — Ferramentas do dia a dia

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,react,nextjs,vite,tailwind,py,fastapi,java,spring,nodejs,postgres,mysql,redis,docker,linux,git,githubactions,vercel&perline=9" alt="Stack principal" />

<br/><br/>

<sub>Também trabalho com PHP, Supabase, SQLAlchemy, Pydantic, Alembic, Caddy, Nginx e n8n.</sub>

</div>

### `04` — Atividade

<div align="center">

<img src="./assets/stats.svg" alt="Panorama de contribuições" width="440" />
<img src="./assets/langs.svg" alt="Linguagens mais usadas" width="440" />

<br/><br/>

<img src="https://streak-stats.demolab.com?user=SolariP1&hide_border=true&background=0D1117&stroke=A78BFA&ring=A78BFA&fire=EC4899&currStreakNum=FFFFFF&sideNums=C9D1D9&currStreakLabel=A78BFA&sideLabels=C9D1D9&dates=8B949E" alt="Sequência de commits" width="90%" />

<br/><br/>

<img src="https://raw.githubusercontent.com/SolariP1/SolariP1/output/snake.svg" width="100%" alt="Grade de contribuições" />

</div>

---

<div align="center">

Formado em Desenvolvimento de Sistemas (SESI/SENAI) · cursando Análise e Desenvolvimento de Sistemas (SENAI Fatesg)

**Aberto a oportunidades Júnior/Pleno remotas e a projetos freelance de sites e lojas virtuais.**

<sub>Goiânia/GO — <a href="mailto:almeida091123@gmail.com">almeida091123@gmail.com</a></sub>

</div>
