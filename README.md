# AI-Driven Sales Ecosystem (Next.js 16 + Gemini 2.0)

**Role:** Lead Full Stack Developer & AI Engineer  
**Timeline:** Nov 2025 - Jan 2026  
**Location:** Dubai, UAE

## 🚀 Project Overview
Architected and deployed a fully autonomous **AI-powered Sales & Operations Platform** for a Dubai-based IT services firm. The system moved beyond traditional static web presence to a "Digital Employee" model, integrating **Google Gemini 2.0 Flash** for RAG-based customer support and **n8n** for backend workflow automation.

> **Key Achievement:** Replaced manual lead qualification with an autonomous AI agent, reducing response time from hours to seconds and saving an estimated 4,000 AED/month in operational overhead.

---

## 🛠️ Tech Stack
*   **Frontend:** Next.js 16 (App Router), TypeScript, Tailwind CSS 4, Framer Motion.
*   **AI Engine:** Google Gemini 2.0 Flash, Vector Embeddings (RAG) for product knowledge.
*   **Backend & DB:** PostgreSQL, Prisma ORM, Node.js.
*   **Automation:** n8n (Self-hosted) for workflow orchestration and CRM syncing.
*   **DevOps:** Docker, Caddy (Reverse Proxy), CI/CD pipelines.

---

## 💡 Key Features Implemented

### 1. RAG-Powered AI Sales Agent
*   **Challenge:** The client had complex product documentation (TallyPrime) that customers found hard to navigate.
*   **Solution:** Built a Retrieval-Augmented Generation (RAG) system.
    *   Ingested product manuals into a vector database.
    *   Used **Gemini 2.0 Flash** to reason across the data and provide accurate, context-aware answers.
    *   *Result:* Customers get instant "How-to" support and product recommendations without human intervention.

### 2. Autonomous Lead Operations (n8n)
*   **Challenge:** Leads from contact forms were often lost or manually entered into spreadsheets.
*   **Solution:** Deployed an n8n orchestration layer.
    *   **Trigger:** User chats with AI or submits a form.
    *   **Process:** AI qualifies the lead -> n8n sanitizes data -> Writes to PostgreSQL.
    *   **Notify:** Automated alerts sent to the Sales Director via Email/API.

### 3. Enterprise-Grade Performance
*   **Hybrid Rate Limiting:** Implemented custom rate-limiting (Upstash Redis pattern) to prevent AI API abuse.
*   **SEO Optimization:** Achieved 100/100 Lighthouse scores using Next.js Server Components and dynamic metadata generation for the UAE region.

---

## 🏗️ Architecture
*(Insert System Diagram Here)*

The system uses a **Decoupled Monolith** architecture:
1.  **Client:** Next.js handles the UI and fast static serving.
2.  **Gateway:** Caddy manages SSL and routes traffic.
3.  **Brain:** n8n acts as the logic controller, connecting the DB, AI, and External APIs.

---

## 📈 Impact
*   **Cost Savings:** Automated the workload of 1 Junior Support Staff.
*   **Conversion:** Reduced "Time-to-Answer" for complex queries from ~4 hours to <2 seconds.
*   **Scalability:** Dockerized deployment allows the system to be moved to any cloud provider (AWS/DigitalOcean) instantly.
