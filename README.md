## Olá, eu sou o Mateus 👋

Desenvolvedor **full stack** e **líder técnico**, com foco em **PHP/Laravel, Vue.js e MySQL**. Nos projetos pessoais, venho me aprofundando em **mensageria** (RabbitMQ, SNS/SQS e Kafka) e em **Go**, com foco em segurança. Trabalho com sistemas web para o setor financeiro: lidero um time de desenvolvimento, participo das decisões de arquitetura e continuo programando todo dia.

- 🔧 No dia a dia: modernização de sistemas legados, APIs e integrações entre sistemas, otimização de banco de dados e Docker
- 🧭 Também conduzo code review, padrões de desenvolvimento e CI/CD
- 💼 Aceito projetos freelance: sistemas web, automações, integrações e sites

### Projetos em destaque

#### 🔐 [burnbox](https://github.com/MateusMontan/burnbox)

Compartilhamento de segredos de uso único, em **Go**. O segredo é cifrado no cliente e o servidor nunca vê o conteúdo nem a chave.

- CLI, API REST e página web para ler o segredo
- Modo destinatário com criptografia híbrida pós-quântica (ML-KEM-768 + X25519), pela linha de comando
- Na `main`, ainda sem release: página web de envio e webhooks assinados

`Go` `SQLite` `XChaCha20-Poly1305` `Argon2id` `WebAssembly` `Docker`

> Pré-1.0 (a última release, `v0.3.0`, é um *pre-release*) e **sem auditoria externa**: não use para segredos reais.

#### 📨 [credit-messaging](https://github.com/MateusMontan/credit-messaging)

Projeto de estudo de **mensageria na prática**: ao aprovar uma proposta de crédito, contrato, assinatura, e-mail e auditoria acontecem de forma assíncrona.

- Outbox transacional, idempotência, retry com backoff e DLQ
- RabbitMQ, SNS + SQS (no LocalStack) e auditoria em Kafka (Redpanda)
- API em Laravel e consumer de auditoria em NestJS, com as decisões registradas em ADRs

`PHP` `Laravel` `NestJS` `RabbitMQ` `SNS/SQS` `Kafka` `MySQL` `Redis` `MongoDB`

**Os dois conversam:** o burnbox avisa, por webhook assinado, quando um segredo é criado, lido ou expira, e o credit-messaging registra o evento na auditoria, sem receber o conteúdo nem a chave ([como ligar](https://github.com/MateusMontan/credit-messaging#auditoria-de-segredos-burnbox)).

### Tecnologias

`PHP` `Laravel` `Vue.js` `TypeScript` `JavaScript` `Node.js` `NestJS` `Go` `Python` `MySQL` `Redis` `RabbitMQ` `Kafka` `Docker` `AWS` `GitLab CI`

### Projetos de portfólio

Projetos de demonstração, com dados fictícios, que mostram o tipo de trabalho que entrego:

| Projeto | O que é | Tecnologias |
|---|---|---|
| [Visualizador 3D para arquitetura](https://github.com/MateusMontan/visualizador-3d) · [ver demo](https://mateusmontan.github.io/visualizador-3d/?p=casa-piscina-9c4e) | Projeto de arquitetura em 3D no navegador, com passeio, troca de materiais e luz do sol por horário | JavaScript, Three.js, Cloudflare Workers, R2 |
| [Agenda (Laravel + Vue)](https://github.com/MateusMontan/agenda-laravel-vue) | Sistema de agendamento que impede conflitos de horário, com painel de indicadores e 58 testes | Laravel 12, Vue 3, TypeScript, Inertia, MySQL, Docker |
| [Painel de vendas em Python](https://github.com/MateusMontan/dashboard-vendas-python) · [ver painel](https://mateusmontan.github.io/dashboard-vendas-python/) | Lê uma planilha Excel, corrige os dados e gera um dashboard interativo e um resumo com curva ABC | Python, pandas, Plotly, openpyxl |
| [Formulário → Sheets → WhatsApp](https://github.com/MateusMontan/formulario-planilha-whatsapp) · [ver demo](https://mateusmontan.github.io/formulario-planilha-whatsapp/public/) | Grava os contatos de um site no Google Sheets e confirma pelo WhatsApp (API oficial) | TypeScript, Cloudflare Workers |
| [Landing page para contabilidade](https://github.com/MateusMontan/landing-contabilidade) · [ver página](https://mateusmontan.github.io/landing-contabilidade/) | Página de vendas com planos mensal/anual, recomendação de plano e pedido de proposta pelo WhatsApp | Astro, Tailwind CSS, TypeScript |
| [Site para barbearia](https://github.com/MateusMontan/barbearia-navalha-de-ouro) · [ver site](https://mateusmontan.github.io/barbearia-navalha-de-ouro/) | Página única, responsiva, com agendamento pelo WhatsApp | HTML, CSS, JavaScript |
| [Relatório de QA e UX](https://github.com/MateusMontan/modelo-relatorio-qa-ux) · [ver relatório](https://mateusmontan.github.io/modelo-relatorio-qa-ux/) | Modelo do relatório que entrego em testes de sites e sistemas | HTML, PDF |

### Contato

[LinkedIn](https://www.linkedin.com/in/mateus-montan-073a19188/)
