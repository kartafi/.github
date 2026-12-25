<div align="center">
  <h1>KartaFI</h1>
</div>

Microservices-based financial document platform automating secure generation and lifecycle management for resumes, invoices, and paystubs.

# StubBill

 Repository Name | Description | Visibility | Team Access | Tech |
| :--- | :--- | :--- | :--- | :--- |
| identity-service | Manages authentication, MFA, and Multi-Tenant Role-Based Access Control (RBAC). | `Private` | Platform Security | React, SpringBoot & Java |
| settings-service | Core application profiles, local tax bracket rules, and platform configuration metadata. | `Private` | Product Core | Ktor with kotlin |
| document-service | Shared utility engine for HTML-to-PDF rendering, crypto-signing, and AWS S3 syncing. | `Private` | Infrastructure | dotnet with c# |
| storage-service | AWS S3 Presigned URL Engine | `Private` | Stateless | Ktor (Kotlin) | 
| billing-service | Unified financial engine processing automated client invoicing and employee paystub payroll. | `Private` | FinTech Team | Angular, SpringBoot & Kotlin |
| resume-service | Human resources data management, resume parsing engines, and candidate portfolio logic. | `Private` | Product Core | React, dotnet & C# |
| notification-service | Asynchronous alert pipeline managing automated emails, SMS, and webhook dispatches. | `Private` | Infrastructure | dotnet & C# |
| audit-service | Immutable, tamper-proof security logging for regulatory compliance (SOC2/GDPR) across data touchpoints. | `Private` | Compliance | Ktor with kotlin | 
| tally-service | Core double-entry accounting engine and journal manager for the corporate chart of accounts. | `Private` | Product Core | dotnet with c# |
| vista-service | Financial intelligence engine and real-time visualization layer for tax-ready corporate statements. | `Private` | Compliance | SpringBoot and Java |
| intake-service | Parses your raw monthly bank CSV uploads. | `Private` | Product Core | dotnet with C# |

* compensation ( Houses employee profiles, direct deposit banking details, wage configurations, and historical payslip tracking. )
* remit ( Manages the high-stakes calculations for Canadian tax brackets, CPP/EI deductions, and packages your T4 summaries for secure electronic delivery to the CRA. )


## Spring Grid
| Repository Name | Description | Visibility | Team Access | Tech |
| :--- | :--- | :--- | :--- | :--- |

# Calendar-Based Real-Time Agile Board
# Agilvra 

A real-time, calendar-first Agile project management platform structured as **vertical-slice repositories**, where each bounded-context repository houses both its backend microservice and its corresponding micro-frontend UI.

## Repositories Overview

| Repository Name | Previous Name | Description | Visibility | Team Access | Tech |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `nexus-core` | `ticket-graph-service` *(merged `ticket-service` + `dependency-blocker-service`)* | **Tickets, Hierarchy & Dependency Graph:** Manages Epics, Stories, Tasks, Bugs, parent-child trees, and `blocks / blocked-by` dependency chains, paired with the backlog drawer, ticket modals, and dependency connector UI. | Private | Core Ticket & Graph Squad | Spring Boot (Kotlin), PostgreSQL, TypeScript (Micro-Frontend UI) |
| `cadence-engine` | `schedule-capacity-service` *(merged `calendar-service` + `sprint-ceremony-service` + `capacity-availability-service`)* | **Calendar, Sprints & Capacity Planner:** Powers date mapping, sprint lifecycles, Agile ceremonies (Standups, Retros, Releases), developer PTO/holidays, bandwidth math, and nightly task rollovers, paired with the drag-and-drop calendar grid UI. | Private | Calendar & Planning Squad | Spring Boot (Kotlin), PostgreSQL, TypeScript (Micro-Frontend UI) |
| `forge-rules` | `workspace-workflow-service` | **Workspace Config & Workflow Automation:** Manages custom board statuses, WIP limits, and event-driven automation rules (e.g., auto-advancing parent Stories), paired with board settings and rule-builder UI. | Private | Workflow & Config Squad | Spring Boot (Kotlin), PostgreSQL, TypeScript (Micro-Frontend UI) |
| `pulse-telemetry` | `progress-service` | **Real-Time Progress & Pace Monitor:** High-throughput coroutine engine computing live completion percentages (`Task → Story → Epic`) and schedule risk alerts, paired with live progress bars and at-risk badge UI widgets. | Private | Telemetry & Real-Time Squad | Ktor (Kotlin), Redis, TypeScript (Micro-Frontend UI) |
| `chronicle-metrics` | `analytics-service` | **Velocity & Sprint Burn-Up Analytics:** Aggregates completed vs. planned story points, historical team velocity, and sprint burn-up trends, paired with the sprint health header and analytics dashboard UI. | Private | Analytics & Reporting Squad | .NET Core Web API (C#), TimescaleDB, TypeScript (Micro-Frontend UI) |
| `scout-stream` | `collaboration-search-service` *(merged `board-search-filter-service` + `activity-comment-service`)* | **Search, Filtering & Activity Log:** Powers instant multi-facet calendar search/filtering, inline ticket comments, `@mentions`, and rollover audit trails, paired with the top filter bar and comment drawer UI. | Private | Search & Collaboration Squad | .NET Core Web API (C#), Elasticsearch / OpenSearch, MongoDB, TypeScript (Micro-Frontend UI) |
| `bridge-sync` | `external-sync-service` | **External Calendar & Git Integrations:** Two-way sync with Google Calendar, Outlook (`.ics` feeds), and Git commits/PRs to auto-update ticket statuses alongside meetings, paired with the integrations UI. | Private | Integrations Squad | Ktor (Kotlin), PostgreSQL, TypeScript (Micro-Frontend UI) |
| `live-grid` | `realtime-gateway` | **WebSocket Gateway & Micro-Frontend Shell:** Coroutine WebSocket server pushing live state diffs to active clients, paired with the host app shell that stitches all vertical-slice UIs together. | Private | Platform & Core UI Squad | Ktor (Kotlin), Redis Pub/Sub, TypeScript (Module Federation / Shell) |
| `proto-bus` | `event-contracts` | **Shared Event & UI Contracts:** Single source of truth for Protobuf event schemas (auto-generating Kotlin, C#, and TypeScript models) and shared UI design tokens across all repositories. | Private | All Engineering Squads | Protocol Buffers (`.proto`), TypeScript |


# Forge — Custom Project Scaffolder

**Forge** is an internal project scaffolding platform (similar to `start.spring.io`) designed to generate production-ready microservices using custom organization boilerplates. It supports multi-stack code generation across **Spring Boot (Java/Kotlin)**, **Ktor (Kotlin)**, and **ASP.NET Core Web API (C#)**, alongside automated **GitHub repository provisioning** and custom repository settings configuration.

Built on top of an existing **Consul Service Mesh** and **Identity Service**, Forge decouples template rendering from GitHub orchestration through an event-driven microservice architecture.

---

## Repository Architecture

| Repository Name | Previous Name | Description | Visibility | Team Access | Tech |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `launchpad-ui` | `scaffold-portal-ui` | Web portal for configuring project specs, picking dependencies, and customizing GitHub repository settings. | Private | Frontend Team (`Write`), Platform Team (`Admin`) | React / Next.js, TypeScript, Tailwind CSS |
| `blueprint-registry` | `scaffold-catalog-service` | Serves available tech stacks, dependency matrices, framework versions, and template metadata. | Private | Platform Team (`Admin`), Backend Team (`Write`) | Ktor (Kotlin), PostgreSQL, Redis |
| `forge-conductor` | `scaffold-orchestrator` | Core orchestrator that validates requests, tracks generation job states, and emits broker events. | Private | Platform Team (`Admin`) | Spring Boot (Kotlin), Kafka / RabbitMQ |
| `anvil-jvm` | `scaffold-worker-jvm` | Code generator worker for Spring Boot and Ktor boilerplates, configuring Gradle/Maven builds. | Private | JVM Platform Team (`Admin`), Backend Team (`Write`) | Java / Kotlin, Mustache / OpenRewrite |
| `anvil-dotnet` | `scaffold-worker-dotnet` | Code generator worker for .NET Web API boilerplates, configuring `.csproj` and NuGet packages. | Private | .NET Platform Team (`Admin`), Backend Team (`Write`) | C# (.NET 8+), `dotnet new` Templating Engine |
| `octo-provisioner` | `scaffold-github-service` | Consumes generation events, creates GitHub repos, pushes atomic initial commits, and sets branch rules. | Private | Platform Team (`Admin`), DevOps Team (`Write`) | C# (.NET) or Spring Boot (Kotlin), Octokit |
| `blueprints-jvm` | `scaffold-templates-jvm` | Versioned repository housing raw custom starter boilerplates for Spring Boot and Ktor. | Internal | All Engineering (`Read`), Architects (`Maintain`) | Spring Boot, Ktor, Gradle / Maven |
| `blueprints-dotnet` | `scaffold-templates-dotnet` | Versioned repository housing raw custom starter boilerplates for .NET Web APIs. | Internal | All Engineering (`Read`), Architects (`Maintain`) | C# (.NET), `.template.config` |
| `blueprints-frontend` | `scaffold-templates-frontend` | Versioned repository housing raw custom starter boilerplates for React + TypeScript (Vite) apps. | Internal | All Engineering (`Read`), Frontend Architects (`Maintain`) | React, TypeScript, Vite |

