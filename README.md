# Moatyard

**Self-hosted AI workspace for companies, with full source code.** One private place for Claude, GPT, Gemini and your own models.

![Moatyard: an AI workspace your company runs itself](images/01-cover.png)

People already paste customer names and contracts into AI chats. Banning it doesn't work. A private workspace with rules does.

Moatyard is a complete AI workspace that runs on your own servers. Employees get one place for every model. Administrators decide what may leave the network, what it may cost, and can see what happened. You get the full source code.

## What employees get

- **Chat with any model.** Claude, GPT, Gemini, and local models through Ollama or vLLM. Attach PDF, Word and text files, switch model mid-conversation, search old conversations.
- **Compare.** The same question to two models, side by side, with time and cost.
- **Knowledge base.** Answers from company documents, with the document and the page.
- **Prompt library.** Shared prompts with fields to fill in and a version history.
- **Agents.** They sort a ticket, leave a note and draft the reply, and wait for a person where you want them to.

![Knowledge base](images/07-knowledge.png)

![Agents](images/08-agents.png)

## What administrators control

- **Personal data.** Names, emails, phone numbers, IBANs, card numbers and IP addresses are looked for in every message. Mask them, keep the message on your own models, or refuse it. The real values are put back in the answer.
- **Model routing.** Easy questions go to an inexpensive model, hard ones to a strong one. Every answer says why its model was chosen.
- **Spending.** Monthly budgets for each workspace and person that warn or block. Reports by model and person, CSV export.
- **Audit trail.** Who asked which model, what was found, which rule applied. Append-only and hash-chained.
- **Access.** Single sign-on with OpenID Connect or SAML, people and groups from your directory over SCIM, separate workspaces.
- **Data lifetime.** Retention periods, export and erasure of one person's data.

![Personal data masking](images/02-masking.png)

![Rules](images/03-rules.png)

![Model routing](images/04-routing.png)

![Spending](images/05-spend.png)

![Audit trail](images/06-audit.png)

![People and access](images/09-people.png)

## What IT gets

- **Docker Compose** installation with nightly backups, a Helm chart, and a bundle for networks without internet access.
- **Sealed backups** that only your key can open, and a restore that checks the file first.
- **Metrics and health checks** for Prometheus.
- **Guides in PDF:** 40 pages for users, 45 for operations, and a two-page quick start.

## If you install software for clients

- **Your name on it.** One command renames the product on the screens, in the guides, the packages and the database.
- **Your licence keys.** Issue signed licence files for each client with a term and a number of people. They are checked offline, and there is no server of ours in between.
- **Your price.** Charge what you like. We take no share.

![The product under your own name](images/10-your-name.png)

## For developers

- TypeScript in one pnpm monorepo: Fastify 5, React 18, PostgreSQL 16 with pgvector, Redis.
- 870+ automated tests, including a rollback of every database migration.
- Model providers, connected systems and storage sit behind interfaces. Add yours without touching the core.

![What is in the archive](images/11-inside.png)

## Try it in a few minutes

```bash
pnpm install
cp .env.example .env
pnpm dev          # no database and no keys needed; answers come from Ollama
```

The quick start guide sets up the full installation in Docker, with sign-in and a demo helpdesk.

## Good to know before you buy

- You bring your own model accounts. Anthropic, OpenAI and Google bill you directly. Local models need your own hardware.
- Masking works with patterns, word lists and context. It finds common forms of personal data, not every form. Names are recognized best in English, Polish, German, Ukrainian and Russian. The only national ID number it knows is the Polish PESEL.
- Images are not masked. By default they are only sent to a local model that can read them.
- Scanned documents without text are not read. There is no OCR.
- Agents come with one connector, to the demo helpdesk in the package. Connectors to your real systems are yours to write, with that one as the example.
- The interface is in English.
- Installation with Docker Compose, sign-in through Keycloak, local models, backup and restore were tested on a running installation. The adapters for Anthropic, OpenAI and Google were tested against stand-in servers, and the Helm chart was checked but not run on a cluster. Test with your own accounts first.
- The security review in the package is our own. It is not a third-party audit or a certificate.
- The screenshots show the real app with a made-up company. The model answers in them were scripted.
- You receive a ZIP archive, without access to a Git repository. Support is not included.

**Requirements:** Docker with Compose 2.24 or newer and 8 GB of memory for the full installation. Node.js 22 and pnpm 9 to build it and issue licence files.

## Licenses and prices

One-time payment, no subscription.

| License | Who can use it | Price at launch | |
|---|---|---|---|
| **Company** | One company, any number of people and servers | $399 | [Buy](https://buy.polar.sh/polar_cl_pvhnERExJF4XH0Xh2PtZmvK7yPu9jlrqTRqBr4cysKd) |
| **Partner** | Your company and your clients. Install, host and rebrand it for them | $999 | [Buy](https://buy.polar.sh/polar_cl_6YSsmPHx2t8SsX4l8lPP2MJOEAU2Jx5FBEhsf33ThXc) |

Both licenses come with the same files. Every update is free for as long as the product is sold. You may change anything. You may not resell or publish the source code, or offer it to others as a starter kit. The full text is in [EULA.md](EULA.md).

## Where to buy

Use the links in the table above. You pay through [Polar](https://polar.sh) and then download the ZIP archive. If you
have ordered here before, Polar first sends a sign-in code to your email.

**Refunds:** you receive source code, which can't be returned, so the price is not refundable once you have
downloaded it, except where the law or Polar's refund policy says otherwise.

This repository is the product page: it holds the description and the screenshots, not the source code.

Questions: sourceparcel@gmail.com
