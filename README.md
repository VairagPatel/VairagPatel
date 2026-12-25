<div align="center">

```
██╗   ██╗ █████╗ ██╗██████╗  █████╗  ██████╗
██║   ██║██╔══██╗██║██╔══██╗██╔══██╗██╔════╝
██║   ██║███████║██║██████╔╝███████║██║  ███╗
╚██╗ ██╔╝██╔══██║██║██╔══██╗██╔══██║██║   ██║
 ╚████╔╝ ██║  ██║██║██║  ██║██║  ██║╚██████╔╝
  ╚═══╝  ╚═╝  ╚═╝╚═╝╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝
```

<img src="https://readme-typing-svg.herokuapp.com?font=Share+Tech+Mono&pause=800&color=E74C3C&center=true&vCenter=true&width=700&lines=Software+Development+Engineer;Java+%7C+Spring+Boot+%7C+Microservices;TypeScript+%7C+Next.js+%7C+React;PostgreSQL+%7C+Supabase+%7C+Redis;System+Design+%7C+Cloud+%7C+DevOps;Building+Production+Software" alt="Typing SVG" />

<br/>

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-vairagakbari-c0392b?style=flat-square&logo=linkedin&logoColor=white&labelColor=0a0a0a)](https://www.linkedin.com/in/vairagakbari)
[![Portfolio](https://img.shields.io/badge/PORTFOLIO-LIVE-c0392b?style=flat-square&logo=googlechrome&logoColor=white&labelColor=0a0a0a)](https://vairagakbari.in/)
[![Gmail](https://img.shields.io/badge/GMAIL-vairag.techwork-c0392b?style=flat-square&logo=gmail&logoColor=white&labelColor=0a0a0a)](mailto:vairag.techwork@gmail.com)
[![GitHub](https://img.shields.io/badge/GITHUB-vairagpatel-c0392b?style=flat-square&logo=github&logoColor=white&labelColor=0a0a0a)](https://github.com/VairagPatel)

</div>

---

```
// SYSTEM STATUS ───────────────────────────────────────────────────────

[ NAME      ]  Vairag Akbari
[ ROLE      ]  Software Development Engineer
[ EDUCATION ]  B.Tech CSE · VIT Bhopal · CGPA 8.43/10 · 2022–2026
[ LOCATION  ]  Bangalore, India
[ LANGUAGES ]  Java · TypeScript · JavaScript · SQL
[ FOCUS     ]  Backend Engineering · Full-Stack Development
[ INTERESTS ]  Distributed Systems · System Design · AI Integration
[ DSA       ]  400+ LeetCode Problems Solved

// ─────────────────────────────────────────────────────────────────────
```

---

## `// 01 ─ ENGINEERING ARCHITECTURE`

I build backend services, full-stack applications and database-driven systems. My work spans API design, authentication, inventory management, order fulfilment, third-party integrations and deployment.

```
                    ┌──────────────────────────────┐
                    │       CLIENT LAYER           │
                    │ React · Next.js · TypeScript │
                    └──────────────┬───────────────┘
                                   │
                              HTTPS / WSS
                                   │
                    ┌──────────────▼───────────────┐
                    │        API LAYER             │
                    │   Nginx · Spring Boot        │
                    │   Next.js Server Actions     │
                    └──────────────┬───────────────┘
                                   │
                         JWT · OAuth 2.0 · RBAC
                                   │
        ┌──────────────────────────┼──────────────────────────┐
        │                          │                          │
┌───────▼────────┐       ┌─────────▼────────┐       ┌─────────▼────────┐
│ AUTHENTICATION │       │ BUSINESS LOGIC   │       │  INTEGRATIONS    │
│ Spring Security│       │ Orders · Stock   │       │ Shopify · AI APIs│
│ JWT · OAuth    │       │ Invoices · QC    │       │ Payments · APIs  │
└───────┬────────┘       └─────────┬────────┘       └─────────┬────────┘
        │                          │                          │
        └──────────────────────────┼──────────────────────────┘
                                   │
                    ┌──────────────▼───────────────┐
                    │       DATABASE LAYER         │
                    │ PostgreSQL · MySQL · MongoDB │
                    │      Supabase · Redis        │
                    └──────────────┬───────────────┘
                                   │
                    ┌──────────────▼───────────────┐
                    │    INFRASTRUCTURE & CI/CD    │
                    │ Docker · AWS EC2 · Vercel    │
                    │ GitHub Actions · Nginx       │
                    └──────────────────────────────┘
```

---

## `// 02 ─ SOFTWARE ENGINEERING EXPERIENCE`

### `[ ORDER MANAGEMENT SYSTEM & STORE MANAGEMENT TOOL ]`

**Full-Stack Engineering · November–December 2026**

![Next.js](https://img.shields.io/badge/Next.js_14-0a0a0a?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_18-0a0a0a?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript_5-0a0a0a?style=flat-square&logo=typescript&logoColor=3178C6)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0a0a0a?style=flat-square&logo=postgresql&logoColor=4169E1)
![Supabase](https://img.shields.io/badge/Supabase-0a0a0a?style=flat-square&logo=supabase&logoColor=3FCF8E)
![Vercel](https://img.shields.io/badge/Vercel-0a0a0a?style=flat-square&logo=vercel&logoColor=white)
![Vitest](https://img.shields.io/badge/Vitest-0a0a0a?style=flat-square&logo=vitest&logoColor=6E9F18)

<details open>
<summary><b>01. Inventory Management & Stock Ledger</b></summary>

<br/>

- Built an end-to-end inventory workflow covering HQ allocation, split shipments, store receipts and stock reconciliation.
- Implemented a PostgreSQL inventory ledger that preserves historical movements and records subsequent corrections separately.
- Developed low-stock alerts, daily inventory checks and automated staff notifications.
- Built mobile-responsive supply management screens for store staff.
- Implemented SQL migrations, database functions, triggers and views.

</details>

<details open>
<summary><b>02. Authentication & Role-Based Access Control</b></summary>

<br/>

- Implemented role-based access control across middleware, navigation, pages and server actions.
- Developed configurable role overrides and permission management.
- Enforced store-level access restrictions for inventory operations.
- Implemented read-only and management-level permissions across application modules.

</details>

<details open>
<summary><b>03. Order Management & Parcel Routing</b></summary>

<br/>

- Built parcel-level destination changes and reversal workflows before dispatch.
- Supported orders containing multiple items with different delivery destinations.
- Synchronized destination changes across order details, dispatch desks and pickup queues.
- Integrated Shopify destination updates with retry handling.
- Implemented courier cancellation, rollback handling and Porter handoff tracking.
- Added automated WhatsApp notifications and daily staff digests.

</details>

<details>
<summary><b>04. Database Optimization & Order Processing</b></summary>

<br/>

- Resolved empty order queues caused by large database lookups using batched queries.
- Implemented field-aware order search with exact-match prioritization.
- Developed order holds that pause turnaround-time calculations and prevent premature fulfilment.
- Added dispatch-route filters and turnaround-time reporting.
- Improved order visibility across multiple operational stations.

</details>

<details>
<summary><b>05. Quality Control & Workflow Engineering</b></summary>

<br/>

- Developed prescription validation and lens-power calculation workflows.
- Implemented validation against stale confirmations, refunds and invalid prescription data.
- Integrated troubleshooting indicators across production stations.
- Built SLA breach alerts for packing and dispatch quality control.
- Improved order-level notes, feedback visibility and exception handling.

</details>

<details>
<summary><b>06. Testing, Automation & Deployment</b></summary>

<br/>

- Used Vitest for application logic testing.
- Developed SQL test packs and PGlite tests for migrations, inventory movements and database rules.
- Implemented scheduled jobs and Supabase Edge Functions for automated notifications.
- Integrated Resend for transactional staff emails.
- Worked with Vercel preview and production environments.
- Documented database migrations, deployment procedures and rollout checks.

</details>

---

### `[ ENGINEERING WORKFLOW ]`

```text
Feature Requirements
        │
        ▼
Database Schema & API Design
        │
        ▼
Implementation ──────► Frontend + Backend + SQL
        │
        ▼
Testing ─────────────► Vitest + PGlite + SQL Tests
        │
        ▼
GitHub Pull Request
        │
        ▼
Preview Deployment ──► Vercel
        │
        ▼
QA & Validation
        │
        ▼
Production Deployment
```

---

## `// 03 ─ PRODUCTION PROJECTS`

<table>
<tr>
<td width="50%" valign="top">

### [`[ INVOIZO ]`](https://github.com/VairagPatel/Invoizo)

**Invoicing & Payment Platform**

`Jan–Mar 2026`

![Spring Boot](https://img.shields.io/badge/Spring_Boot-0a0a0a?style=flat-square&logo=springboot&logoColor=6DB33F)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0a0a0a?style=flat-square&logo=postgresql&logoColor=4169E1)
![MongoDB](https://img.shields.io/badge/MongoDB-0a0a0a?style=flat-square&logo=mongodb&logoColor=47A248)
![Docker](https://img.shields.io/badge/Docker-0a0a0a?style=flat-square&logo=docker&logoColor=2496ED)
![Razorpay](https://img.shields.io/badge/Razorpay-0a0a0a?style=flat-square&logo=razorpay&logoColor=02042B)

- PostgreSQL and MongoDB architecture
- JWT authentication and Google OAuth
- Spring Security and RBAC
- GST computation engine
- PDF invoice generation
- Razorpay payment webhooks
- Real-time WebSocket updates
- CSV analytics with Apache POI
- Docker and CI/CD deployment

[![Repository](https://img.shields.io/badge/VIEW_REPOSITORY-c0392b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/VairagPatel/Invoizo)

</td>
<td width="50%" valign="top">

### [`[ LUMI.AI ]`](https://github.com/VairagPatel/Lumi.AI)

**AI Generation Platform**

`Oct–Dec 2025`

![Spring Boot](https://img.shields.io/badge/Spring_Boot-0a0a0a?style=flat-square&logo=springboot&logoColor=6DB33F)
![Redis](https://img.shields.io/badge/Redis-0a0a0a?style=flat-square&logo=redis&logoColor=DC382D)
![MySQL](https://img.shields.io/badge/MySQL-0a0a0a?style=flat-square&logo=mysql&logoColor=4479A1)
![Docker](https://img.shields.io/badge/Docker-0a0a0a?style=flat-square&logo=docker&logoColor=2496ED)
![Gemini](https://img.shields.io/badge/Gemini_AI-0a0a0a?style=flat-square&logo=google&logoColor=4285F4)

- Gemini, Stability AI and Replicate APIs
- Credit-based payment system
- Razorpay integration
- Google OAuth authentication
- Spring Security and RBAC
- Redis caching
- Asynchronous request processing
- Docker multi-stage builds
- Nginx reverse proxy deployment

[![Repository](https://img.shields.io/badge/VIEW_REPOSITORY-c0392b?style=for-the-badge&logo=github&logoColor=white)](https://github.com/VairagPatel/Lumi.AI)

</td>
</tr>
</table>

<div align="center">

[![Explore](https://img.shields.io/badge/EXPLORE_ALL_REPOSITORIES-141414?style=for-the-badge&logo=github&logoColor=e74c3c)](https://github.com/VairagPatel?tab=repositories)

</div>

---

## `// 04 ─ TECH STACK`

<div align="center">

**PROGRAMMING LANGUAGES**

![Java](https://img.shields.io/badge/Java-c0392b?style=for-the-badge&logo=openjdk&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-141414?style=for-the-badge&logo=typescript&logoColor=3178C6)
![JavaScript](https://img.shields.io/badge/JavaScript-141414?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![SQL](https://img.shields.io/badge/SQL-c0392b?style=for-the-badge&logo=postgresql&logoColor=white)

<br/>

**BACKEND ENGINEERING**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-141414?style=for-the-badge&logo=springboot&logoColor=6DB33F)
![Spring Security](https://img.shields.io/badge/Spring_Security-141414?style=for-the-badge&logo=springsecurity&logoColor=6DB33F)
![Spring MVC](https://img.shields.io/badge/Spring_MVC-141414?style=for-the-badge&logo=spring&logoColor=6DB33F)
![WebFlux](https://img.shields.io/badge/WebFlux-141414?style=for-the-badge&logo=spring&logoColor=6DB33F)
![JPA Hibernate](https://img.shields.io/badge/JPA_Hibernate-141414?style=for-the-badge&logo=hibernate&logoColor=59666C)
![JWT](https://img.shields.io/badge/JWT-c0392b?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![OAuth2](https://img.shields.io/badge/OAuth_2.0-141414?style=for-the-badge&logo=auth0&logoColor=white)
![REST API](https://img.shields.io/badge/REST_APIs-c0392b?style=for-the-badge&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-141414?style=for-the-badge&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-141414?style=for-the-badge&logoColor=white)

<br/>

**FRONTEND ENGINEERING**

![Next.js](https://img.shields.io/badge/Next.js-c0392b?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-141414?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-141414?style=for-the-badge&logo=typescript&logoColor=3178C6)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-141414?style=for-the-badge&logo=tailwindcss&logoColor=38B2AC)
![HTML5](https://img.shields.io/badge/HTML5-141414?style=for-the-badge&logo=html5&logoColor=E34F26)
![CSS3](https://img.shields.io/badge/CSS3-141414?style=for-the-badge&logo=css&logoColor=1572B6)

<br/>

**DATABASES & CACHING**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-141414?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![Supabase](https://img.shields.io/badge/Supabase-141414?style=for-the-badge&logo=supabase&logoColor=3FCF8E)
![MySQL](https://img.shields.io/badge/MySQL-141414?style=for-the-badge&logo=mysql&logoColor=4479A1)
![MongoDB](https://img.shields.io/badge/MongoDB-141414?style=for-the-badge&logo=mongodb&logoColor=47A248)
![Redis](https://img.shields.io/badge/Redis-c0392b?style=for-the-badge&logo=redis&logoColor=white)

<br/>

**DEVOPS & CLOUD**

![Docker](https://img.shields.io/badge/Docker-141414?style=for-the-badge&logo=docker&logoColor=2496ED)
![Docker Compose](https://img.shields.io/badge/Docker_Compose-141414?style=for-the-badge&logo=docker&logoColor=2496ED)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-c0392b?style=for-the-badge&logo=amazonec2&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-141414?style=for-the-badge&logo=vercel&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-141414?style=for-the-badge&logo=githubactions&logoColor=2088FF)
![Nginx](https://img.shields.io/badge/Nginx-141414?style=for-the-badge&logo=nginx&logoColor=009639)
![Maven](https://img.shields.io/badge/Maven-141414?style=for-the-badge&logo=apachemaven&logoColor=C71A36)

<br/>

**TESTING & DEVELOPMENT TOOLS**

![Vitest](https://img.shields.io/badge/Vitest-141414?style=for-the-badge&logo=vitest&logoColor=6E9F18)
![PGlite](https://img.shields.io/badge/PGlite-141414?style=for-the-badge&logo=postgresql&logoColor=4169E1)
![Git](https://img.shields.io/badge/Git-c0392b?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-141414?style=for-the-badge&logo=github&logoColor=white)
![Linear](https://img.shields.io/badge/Linear-141414?style=for-the-badge&logo=linear&logoColor=5E6AD2)
![Claude Code](https://img.shields.io/badge/Claude_Code-141414?style=for-the-badge&logo=claude&logoColor=D97757)

<br/>

**AI & CLOUD INTEGRATIONS**

![Gemini](https://img.shields.io/badge/Google_Gemini-141414?style=for-the-badge&logo=googlegemini&logoColor=4285F4)
![Stability AI](https://img.shields.io/badge/Stability_AI-141414?style=for-the-badge&logoColor=white)
![Replicate](https://img.shields.io/badge/Replicate-141414?style=for-the-badge&logo=replicate&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-141414?style=for-the-badge&logo=cloudinary&logoColor=3448C5)

<br/>

**PAYMENTS & THIRD-PARTY APIs**

![Razorpay](https://img.shields.io/badge/Razorpay-c0392b?style=for-the-badge&logo=razorpay&logoColor=white)
![PayPal](https://img.shields.io/badge/PayPal_API-141414?style=for-the-badge&logo=paypal&logoColor=003087)
![Shopify](https://img.shields.io/badge/Shopify_API-141414?style=for-the-badge&logo=shopify&logoColor=96BF48)
![WhatsApp](https://img.shields.io/badge/WhatsApp_API-141414?style=for-the-badge&logo=whatsapp&logoColor=25D366)
![Resend](https://img.shields.io/badge/Resend-141414?style=for-the-badge&logo=resend&logoColor=white)
![Webhooks](https://img.shields.io/badge/Webhooks-c0392b?style=for-the-badge&logoColor=white)
![Porter](https://img.shields.io/badge/Porter_API-141414?style=for-the-badge&logoColor=white)
![Blitz](https://img.shields.io/badge/Blitz_API-141414?style=for-the-badge&logoColor=white)

</div>

---

## `// 05 ─ METRICS & COMPETITIVE PROGRAMMING`

<div align="center">

```
┌────────────────────────────────────────────────────────────────────┐
│                     COMPETITIVE PROGRAMMING                        │
├────────────────────┬──────────────────────┬────────────────────────┤
│  CODEFORCES        │  LEETCODE            │  CODECHEF              │
│  RANK → 979        │  RANK → 1504         │  RANK → 1428           │
│                    │  400+ SOLVED         │                        │
│                    │  94% ACCEPTANCE      │                        │
└────────────────────┴──────────────────────┴────────────────────────┘
```

<br/>

### `// GITHUB STATISTICS`

<img src="https://github-readme-stats.vercel.app/api?username=VairagPatel&show_icons=true&theme=dark&bg_color=0a0a0a&border_color=c0392b&title_color=e74c3c&icon_color=e74c3c&text_color=e8e8e8&hide_border=false" alt="GitHub Stats" width="49%"/>
<img src="https://github-readme-streak-stats.herokuapp.com?user=VairagPatel&theme=dark&background=0a0a0a&border=c0392b&ring=e74c3c&fire=e74c3c&currStreakLabel=e74c3c&sideLabels=e74c3c&dates=6b6b6b&currStreakNum=e8e8e8&sideNums=e8e8e8" alt="GitHub Streak" width="49%"/>

<br/>
<br/>

### `// MOST USED LANGUAGES`

<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=VairagPatel&layout=compact&theme=dark&bg_color=0a0a0a&border_color=c0392b&title_color=e74c3c&text_color=e8e8e8&langs_count=10" alt="Top Languages" width="48%"/>

<br/>
<br/>

### `// CONTRIBUTION ACTIVITY`

<img src="https://github-readme-activity-graph.vercel.app/graph?username=VairagPatel&bg_color=0a0a0a&color=e74c3c&line=c0392b&point=e74c3c&area=true&area_color=7b1a13&hide_border=false&border_color=1e1e1e" alt="Contribution Graph" width="98%"/>

<br/>
<br/>

### `// LEETCODE STATISTICS`

<a href="https://leetcode.com/u/Vairag0310/">
  <img src="https://leetcard.jacoblin.cool/Vairag0310?theme=dark&font=Share+Tech+Mono&ext=activity&border=1&border_color=c0392b" alt="LeetCode Stats" width="65%"/>
</a>

<br/>
<br/>

[![LeetCode](https://img.shields.io/badge/LEETCODE-Vairag0310-c0392b?style=for-the-badge&logo=leetcode&logoColor=FFA116&labelColor=141414)](https://leetcode.com/u/Vairag0310/)

</div>

---

## `// 06 ─ TECHNICAL CERTIFICATIONS`

```
[ ORACLE         ]  OCI Generative AI Professional              · Oct 2025
[ AWS            ]  Cloud Practitioner Essentials               · Apr 2025
[ DOCKER INC.    ]  Docker Foundations Professional             · Dec 2025
[ CODING BLOCKS  ]  Java & Data Structures and Algorithms       · Jan 2025
[ CISCO/COURSERA ]  The Bits and Bytes of Computer Networking   · 2024
[ IBM            ]  Journey to Cloud: Envisioning Your Solution · 2024
```

<div align="center">

![Oracle](https://img.shields.io/badge/Oracle-OCI_Generative_AI-c0392b?style=flat-square&logoColor=white&labelColor=0a0a0a)
![AWS](https://img.shields.io/badge/AWS-Cloud_Practitioner_Essentials-c0392b?style=flat-square&logoColor=white&labelColor=0a0a0a)
![Docker](https://img.shields.io/badge/Docker-Foundations_Professional-c0392b?style=flat-square&logo=docker&logoColor=white&labelColor=0a0a0a)
![Java](https://img.shields.io/badge/Java-Data_Structures_%26_Algorithms-c0392b?style=flat-square&logo=openjdk&logoColor=white&labelColor=0a0a0a)

</div>

---

## `// 07 ─ TECHNICAL ACHIEVEMENTS`

```
┌────────────────────────────────────────────────────────────────────┐
│                         ACHIEVEMENTS                               │
├────────────────────────────────────────────────────────────────────┤
│                                                                    │
│  ▸ GRABHACK       National Hackathon Finalist · Top 30 Teams       │
│  ▸ LEETCODE       400+ Problems Solved · 94% Acceptance            │
│  ▸ LEETCODE       Rank 1504                                        │
│  ▸ CODEFORCES     Rank 979                                         │
│  ▸ CODECHEF       Rank 1428                                        │
│                                                                    │
└────────────────────────────────────────────────────────────────────┘
```

---

## `// 08 ─ SYSTEM DESIGN PRINCIPLES`

```java
public class VairagAkbari {

    private final String role = "Software Development Engineer";

    private final String[] languages = {
        "Java",
        "TypeScript",
        "JavaScript",
        "SQL"
    };

    private final String[] backend = {
        "Spring Boot",
        "Spring Security",
        "Spring WebFlux",
        "REST APIs",
        "Supabase Edge Functions"
    };

    private final String[] databases = {
        "PostgreSQL",
        "MySQL",
        "MongoDB",
        "Redis"
    };

    private final String[] engineeringPrinciples = {
        "Loose coupling and high cohesion",
        "Stateless authentication with JWT and OAuth 2.0",
        "Role-based access control",
        "Database integrity and transactional consistency",
        "Query optimization and batched lookups",
        "Caching frequently accessed data",
        "Asynchronous processing",
        "Idempotent APIs and retry handling",
        "Automated testing and regression prevention",
        "Containerized deployments and CI/CD"
    };

    public String currentFocus() {
        return "Backend Engineering | Full-Stack Development | System Design";
    }

    public String[] areasOfInterest() {
        return new String[] {
            "Distributed Systems",
            "Database Internals",
            "Cloud Infrastructure",
            "Event-Driven Architecture",
            "AI-Powered Applications"
        };
    }
}
```

---

## `// 09 ─ CURRENT FOCUS`

```yaml
engineering:
  backend:
    - Java and Spring Boot
    - Microservices architecture
    - REST API design
    - Authentication and authorization

  full_stack:
    - Next.js and TypeScript
    - React and Tailwind CSS
    - Server-side application development

  databases:
    - PostgreSQL query optimization
    - Database functions and triggers
    - Schema migrations
    - Transactional consistency
    - Redis caching

  infrastructure:
    - Docker and containerization
    - AWS and Vercel
    - CI/CD pipelines
    - Automated testing

  computer_science:
    - Data structures and algorithms
    - Low-level design
    - High-level system design
    - Distributed systems
```

---

<div align="center">

```
// ───────────────────────────────────────────────────────────────
//
//                   OPEN FOR SDE OPPORTUNITIES
//
//      Backend Engineering · Full-Stack Development
//      Java · Spring Boot · TypeScript · PostgreSQL
//
//      Bangalore, India · vairag.techwork@gmail.com
//
// ───────────────────────────────────────────────────────────────
```

[![LinkedIn](https://img.shields.io/badge/CONNECT_ON_LINKEDIN-c0392b?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vairagakbari)
[![Portfolio](https://img.shields.io/badge/VIEW_PORTFOLIO-141414?style=for-the-badge&logo=googlechrome&logoColor=e74c3c)](https://vairagakbari.in/)
[![Email](https://img.shields.io/badge/SEND_EMAIL-141414?style=for-the-badge&logo=gmail&logoColor=e74c3c)](mailto:vairag.techwork@gmail.com)

<br/>
<br/>

![Profile Views](https://komarev.com/ghpvc/?username=VairagPatel&color=c0392b&style=flat-square&label=PROFILE+VIEWS)

</div>
