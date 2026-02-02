# System Architecture: Brick by Brick

This document provides a comprehensive technical breakdown of how the Tallyworks platform is engineered.

---

## 1. The Global Ecosystem
The platform is designed as a **decoupled monolith**, where the core website handles the UI and Data, while automation and heavy lifting are delegated to specialized services (n8n).

### Components:
-   **Next.js (Web):** Serves the UI and acts as the API gateway.
-   **PostgreSQL (Database):** The single source of truth for products, blog posts, case studies, and leads.
-   **n8n (Automation):** Handles business logic (email notifications, CRM integration, AI Chat orchestration).
-   **Caddy (Edge):** Manages SSL, request routing, and basic security filtering.

---

## 2. Frontend Layer (UI/UX)
-   **Next.js 16 (App Router):** Utilizes Server Components for data fetching (Blog, Products) and Client Components for interactivity (Chat, Forms).
-   **Tailwind CSS 4:** Optimized for performance with a customized brand utility layer.
-   **Framer Motion:** Handles all layout transitions and component animations (Fade-ins, Staggers, Modal scaling).
-   **Asset Pipeline:** 
    -   Images are stored as high-quality **WebP** to minimize payload size.
    -   Logos are processed via a custom `sharp` pipeline to **trim whitespace** and optimize container dimensions.
    -   SVG components are favored over icons for scalability and CSS control.

---

## 3. Data & API Layer
-   **Prisma ORM:** Provides type-safe database access. The schema (`prisma/schema.prisma`) defines relations between Products, Leads, and Content.
-   **Rate Limiting:** A hybrid approach using **Upstash Redis** for high-traffic APIs (Chat) and a custom in-memory store for low-traffic forms.
-   **API Design:** API routes (`app/api/`) act as lightweight proxies. For example, `/api/chat` passes sanitized user input to the n8n AI webhook to avoid exposing backend logic to the browser.

---

## 4. Automation & AI
The AI Chatbot is not hardcoded. It follows this flow:
1.  **Trigger:** User sends a message via `ChatWidget.tsx`.
2.  **Proxy:** Next.js sends the request to `n8n`.
3.  **Process (n8n):**
    -   Queries the PostgreSQL database for product knowledge.
    -   Sends context + question to **Google Gemini 2.0 Flash**.
    -   Formats the response and returns it to the UI.
4.  **Action:** If a user expresses interest, n8n automatically generates a Lead in the database and notifies the sales team.

---

## 5. DevOps & Infrastructure
-   **Dockerization:** The entire stack is containerized. The `Dockerfile` uses a **Multi-stage build**:
    -   **Deps Stage:** Installs and generates Prisma client.
    -   **Builder Stage:** Compiles TypeScript and runs Next.js build.
    -   **Runner Stage:** Minimal Alpine/Slim image running only the `standalone` Next.js server for maximum security and smallest footprint.
-   **Reverse Proxy:** Caddy is used because it provides **Automatic HTTPS** (via Let's Encrypt) without manual certificate management. It routes traffic to the internal Docker network.
-   **Volumes:** Persistent data (Postgres data, n8n configs) is stored in named Docker volumes, ensuring data survives container updates.

---

## 6. Developer Workflow
-   **Local Sync:** Workflows are managed as JSON in `n8n-workflows/`.
-   **Deployment Sync:** The `sync-n8n.sh` script programmatically pushes local JSON workflows to the live n8n instance via API.
-   **Migrations:** Database changes are handled via `prisma migrate deploy` inside the entrypoint script, making deployments zero-touch.

---
*For questions regarding specific modules, refer to the code comments within the relevant directories.*
