# Guilherme Camargo

Sou **Software Engineer** com foco em backend e engenharia de produto. Minha principal experiência está no **financeiro dentro de ERPs** — conectando regra de negócio, produto e arquitetura em sistemas que sustentam a operação de ponta a ponta.

São Paulo, Brasil · Aberto a oportunidades  
[LinkedIn](https://linkedin.com/in/guilherme-lima-camargo-dev) · [Email](mailto:guilhermecamargo.tech@gmail.com)

---

## Sobre mim

Atuo na construção de **ERPs, plataformas SaaS, produtos white-label e sistemas de telefonia**, com foco principal no backend e em soluções orientadas a negócio.

Minha bagagem mais forte está no **domínio financeiro dentro de ERPs**: modelagem de processos, cobrança, pagamentos, emissão fiscal, conciliação e integrações com serviços financeiros e legados. Em sistemas assim, cada detalhe da regra de negócio impacta diretamente o caixa e a confiança do cliente.

Minha atuação vai além do código: envolvo **visão de produto, arquitetura, levantamento de requisitos e análise de processos**. Participo da avaliação de problemas junto a clientes e usuários, transformo necessidades em funcionalidades e comparo alternativas técnicas olhando **viabilidade, custo, escalabilidade, manutenção e posicionamento no mercado**.

> Mais do que *como implementar* uma funcionalidade, busco entender **qual problema ela resolve, para quem, como se encaixa no produto e qual impacto traz para o negócio**.

No meu dia a dia, trabalho com:

- **Backend & Dados:** Node.js, NestJS, Hono, TypeScript, Python, PostgreSQL, Redis e AWS
- **Arquitetura & Assincronia:** APIs REST e GraphQL, microsserviços, filas, workers, retries e webhooks
- **Integrações & Financeiro:** serviços financeiros, emissão fiscal, KYC/KYB, plataformas de comunicação e integrações legadas (incluindo SOAP)
- **Telefonia:** VoIP e PABX integrados a aplicações de negócio e eventos em tempo real

---

## Projetos em destaque

Tenho construído laboratórios públicos de IA aplicada em etapas, olhando cada camada por dentro para resolver onde um prompt único costuma falhar em produção.

<table>
<tr>
<td width="50%" valign="top">

### [RAG Voz](https://github.com/Guig-a/rag-voz)

Assistente de voz que responde com base nos próprios documentos.

Implementei busca semântica no PostgreSQL com `pgvector` e um grafo em `LangGraph` que reescreve a pergunta, avalia se o contexto basta e recusa quando falta base. A mesma lógica atende a API HTTP e a conversa por voz em tempo real com LiveKit.

`Python` `FastAPI` `LangGraph` `pgvector` `LiveKit`

</td>
<td width="50%" valign="top">

### [Agents Lab](https://github.com/Guig-a/agente-ia-lab)

Squad de agentes que transforma um briefing de cliente em especificação.

Separei o fluxo em estado compartilhado — entrevistador, analista, revisor e estimador — com um supervisor escolhendo o próximo passo dentro de limites claros. A pausa para perguntas ao humano é persistida no PostgreSQL e as estimativas são ancoradas em uma tabela somente leitura.

`Python` `FastAPI` `LangGraph` `PostgreSQL` `React`

</td>
</tr>
</table>

---

## Como eu atuo

<table>
<tr>
<td width="50%" valign="top">

### Engineering

**Backend & distributed systems**  
APIs, serviços e arquitetura orientada a domínio

**ERP & SaaS platforms**  
Multi-tenant, white-label e sistemas de negócio — com foco forte no domínio financeiro

**APIs & integrations**  
REST, GraphQL, SOAP e serviços de terceiros

**Microservices**  
Event-driven, modular e escalável

**Cloud infrastructure**  
AWS, GCP, containers e CI/CD

**Async processing & messaging**  
Filas, workers, retries e webhooks

</td>
<td width="50%" valign="top">

### Product

**Product discovery**  
Entender o problema antes da solução

**Requirements & business processes**  
Levantamento, análise e modelagem de processos

**Technical feasibility**  
Viabilidade, custo e complexidade

**Architecture decisions**  
Trade-offs, escalabilidade e manutenção

**Customer evaluation**  
Dores reais de clientes e usuários

**Market & product positioning**  
Diferenciais e alternativas do mercado

</td>
</tr>
</table>

---

## Stack

| Categoria | Tecnologias e práticas |
| --- | --- |
| **Backend** | `Node.js` `NestJS` `Hono` `TypeScript` `JavaScript` `Python` `FastAPI` |
| **IA & Agentes** | `LangGraph` `pgvector` `LiveKit` `Pydantic` |
| **APIs & Contratos** | `REST` `GraphQL` `Apollo` `SOAP` `JWT` `OpenAPI` `Swagger` |
| **Frontend** | `React` `Next.js` `Tailwind CSS` |
| **Dados** | `PostgreSQL` `Redis` `DynamoDB` `Supabase` `Prisma` `SQLAlchemy` |
| **Mensageria** | `RabbitMQ` `Amazon SQS` `Socket.IO` · filas, workers, retries, pub/sub, webhooks |
| **Telefonia** | `VoIP` `PABX` · ramais, APIs de telefonia e eventos em tempo real |
| **Cloud & Infra** | `AWS` (Lambda, S3, EC2, CloudWatch) · `GCP` (Cloud Run) · `Docker` `Pulumi` `GitHub Actions` `Railway` `Vercel` |
| **Arquitetura** | Arquitetura Hexagonal, DDD, Microsserviços, Event-driven, Event Sourcing, Monorepos |
| **Testes** | `Jest` `Supertest` `Cypress` `Pytest` |
| **Tooling** | `pnpm` `Turborepo` `Git` |
