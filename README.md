# Pulsbase Code Examples & Starter Templates (`@pulsbase/examples`)

A curated collection of production-ready starter templates, full-stack Next.js 14 applications, Python AI agent pipelines, and automated CI/CD branching workflows built on **Pulsbase**.

---

## 🚀 Available Starter Projects

| Folder / Project | Tech Stack | Key Superpowers Highlighted |
|---|---|---|
| [`/nextjs-14-semantic-chat`](./nextjs-14-semantic-chat) | Next.js 14 App Router, TypeScript, `@pulsbase/sdk`, Tailwind CSS | Real-time hybrid vector search (`vector_query`), natural language SQL derivation, and AI virtual columns. |
| [`/fastapi-langchain-rag`](./fastapi-langchain-rag) | Python 3.12, FastAPI, LangChain, `pulsbase-python` | Autonomous edge vector indexing, conversational memory retrieval, and Regional Data Residency pinning (`jurisdiction`). |
| [`/github-actions-cluster-branching`](./github-actions-cluster-branching) | GitHub Actions CI/CD, TypeScript, e2e Playwright | Instant **Copy-on-Write Cluster Branching**: clone up to 100GB production replica in <200ms with $0 storage duplication tax during e2e tests. |
| [`/cloudflare-workers-edge-sql`](./cloudflare-workers-edge-sql) | Cloudflare Workers, Hono, `@pulsbase/sdk` | Anycast Global Read Replication with **target 4ms p50 read latency** over HTTP without connection pooling limits. |
| [`/python-auto-healing-agent`](./python-auto-healing-agent) | Python, OpenAI/Groq, `healed_by_ai: true` | Demonstration of **Autonomous Edge Query Self-Healing**: intentional SQL typos diagnosed and repaired automatically at the edge. |

---

## ⚡ How to Run Any Example Locally

1. **Clone this repository**:
   ```bash
   git clone https://github.com/pulsbase/examples.git
   cd examples/nextjs-14-semantic-chat
   ```
2. **Install dependencies**:
   ```bash
   npm install
   ```
3. **Set your environment variables**:
   Create a `.env.local` file with your free Pulsbase credentials:
   ```env
   PULSBASE_API_KEY=sk_live_your_api_key_here
   PULSBASE_WORKSPACE_ID=ws_your_workspace_id
   ```
4. **Start the development server**:
   ```bash
   npm run dev
   ```

---

## 💡 Need an API Key?

Create your free account instantly and get 5 databases with full AI semantic indexing on our **$0 / forever Hobby Plan**:
👉 [Start Free at pulsbase.com/pricing](https://pulsbase.com/pricing)

---

## 🤝 Contributing an Example

Built something awesome with Pulsbase? We would love to feature your project! Please see our [`CONTRIBUTING.md`](https://github.com/pulsbase/.github/blob/main/CONTRIBUTING.md) and open a pull request.
