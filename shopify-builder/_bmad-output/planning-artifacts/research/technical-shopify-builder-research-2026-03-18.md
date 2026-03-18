---
stepsCompleted: [1]
inputDocuments: []
workflowType: 'research'
lastStep: 1
research_type: 'technical'
research_topic: 'Shopify App Builder - Internal Architecture & Implementation'
research_goals: 'Comprehensive deep-dive into how Shopify Builder works under the hood: database schema/structure, builder technology (screens, templates, variables, data binding), rendering pipeline, and internal architecture'
user_name: 'Ahmed'
date: '2026-03-18'
web_research_enabled: true
source_verification: true
---

# Research Report: technical

**Date:** 2026-03-18
**Author:** Ahmed
**Research Type:** technical

---

## Research Overview

[Research overview and methodology will be appended here]

---

## Technical Research Scope Confirmation

**Research Topic:** Shopify App Builder - Internal Architecture & Implementation
**Research Goals:** Comprehensive deep-dive into how Shopify Builder works under the hood: database schema/structure, builder technology (screens, templates, variables, data binding), rendering pipeline, and internal architecture

**Technical Research Scope:**

- Architecture Analysis - design patterns, frameworks, system architecture
- Implementation Approaches - development methodologies, coding patterns
- Technology Stack - languages, frameworks, tools, platforms
- Database Schema & Structure - theme data, section schemas, block definitions, settings storage
- Data Binding & Variables - dynamic data resolution, Liquid object model, variable pipeline
- Integration Patterns - APIs, protocols, interoperability
- Performance Considerations - scalability, optimization, patterns

**Research Methodology:**

- Current web data with rigorous source verification
- Multi-source validation for critical technical claims
- Confidence level framework for uncertain information
- Comprehensive technical coverage with architecture-specific insights

**Scope Confirmed:** 2026-03-18

## Technology Stack Analysis

### Programming Languages

Shopify's platform is a polyglot system with a clear dominant language and specific supporting roles for each technology.

**Ruby (Primary Backend Language)**
Ruby is the backbone of Shopify. The core monolith -- called "Shopify Core" -- contains **over 2.8 million lines of Ruby code** with more than 500,000 commits. It has never been rewritten; the application running today is the same codebase launched circa 2004 (then called "Snowdevil"). Ruby powers:
- The monolith application (admin, checkout, API, and historically storefront logic)
- The Storefront Renderer (SFR) -- a separate Ruby application extracted from the monolith, dedicated to rendering storefronts
- The Liquid template engine -- Liquid is written in Ruby and runs within the Ruby process
- Internal services and Rails Engines that make up the modular components

Shopify invests heavily in Ruby performance, having built **YJIT** (Yet another Just-In-Time compiler), now merged into CRuby itself. YJIT is written in Rust and provides a 10-15% speedup on production workloads.

**C (Performance-Critical Extensions)**
Shopify created **Liquid-C** (open-source at `github.com/Shopify/liquid-c`), a C extension that accelerates template parsing, tokenization, and rendering. Liquid-C converts Liquid templates into **bytecode instructions for a custom VM**, similar to how Ruby, Python, and Java compile to bytecode.

**Rust**
- **YJIT's backend**: The YJIT JIT compiler was ported from C to Rust for memory safety
- **Shopify Functions**: Serverless WebAssembly modules recommended to be written in Rust for performance
- **Compiled extensions**: Optimizing hot paths in the rendering pipeline

**TypeScript / JavaScript (Frontend)**
TypeScript and React power the **Shopify Admin UI**, including the Theme Editor/Customizer. The frontend evolution: jQuery/prototype.js -> Batman.js (custom SPA) -> static HTML/vanilla JS -> **React + TypeScript + GraphQL**. All data fetching from the admin frontend uses GraphQL.

**Go**
Go is used for **systems programming tasks** -- infrastructure tooling, networking utilities, and high-throughput data pipeline components. **Ghostferry** (database shard migration tool) is written in Go.

**Lua**
Lua scripts run inside **OpenResty/Nginx** at the edge/load-balancer layer. The "Sorting Hat" routing component uses Lua-based routing logic.

**Liquid (Domain-Specific Templating Language)**
Shopify's own templating language, created in 2006 and open-sourced. Intentionally **non-evaluating and sandboxed** -- theme authors cannot execute arbitrary code.

_Sources:_
- _https://shopify.engineering/e-commerce-at-scale-inside-shopifys-tech-stack_
- _https://blog.bytebytego.com/p/shopify-tech-stack_
- _https://shopify.engineering/shopify-monolith_
- _https://shopify.engineering/ruby-yjit-is-production-ready_
- _https://github.com/Shopify/liquid-c_

### Development Frameworks and Libraries

**Ruby on Rails (Backend)**
The core monolith is a modular Ruby on Rails application. The monolith is divided into components, each organized as a **Rails Engine** (mini-applications within the same process). Dependency enforcement uses **Packwerk** (static constant reference analyzer) and **Sorbet** (static Ruby type checker).

**React + Remix (Admin Frontend)**
- The Theme Editor is a **React application** embedded within the Shopify Admin
- Shopify's full-stack framework is **Remix** (now React Router), used across Admin, marketing sites, and Hydrogen
- **Polaris Web Components** (GA under API version 2025-10) replaced Polaris React (deprecated October 2025) -- built on native Web Components, framework-agnostic

**Hydrogen (Headless Storefronts)**
React-based framework built on React Router (formerly Remix) for custom headless storefronts. Includes Shopify-optimized components and utilities, built-in Storefront API integration, and streaming SSR.

**Dawn Theme (Reference Implementation)**
Uses native **Custom Elements** (Web Components) for interactive UI patterns -- avoiding framework dependencies. Follows "HTML-first, JavaScript-only-as-needed" philosophy.

_Sources:_
- _https://shopify.dev/changelog/redesign-of-shopify-theme-editor-built-in-react_
- _https://www.shopify.com/partners/blog/polaris-unified-and-for-the-web_
- _https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity_
- _https://shopify.dev/docs/storefronts/headless/hydrogen/fundamentals_

### Database and Storage Technologies

**MySQL (Primary Relational Database)**
MySQL has been Shopify's primary relational database since inception. Key details:
- **Sharding model**: Shops distributed across 100+ shards via pods architecture
- **Scale**: Petabyte-scale data across all pods
- **Replication**: Active-active with dedicated read replicas
- **Query optimization**: Handcrafted, optimized SQL with thin data mapping layer (NOT a full ORM); raw database rows converted to plain Ruby objects
- **Multi-statement feature**: Multiple queries batched into single network round trips
- **Sharding key**: `shop_id` column is the universal sharding key attached to all shop-owned tables

**Vitess (Database Abstraction Layer)**
For the Shop app, Shopify uses Vitess (open-source MySQL abstraction layer):
- **VTGate**: Proxy performing query planning, transaction coordination, and routing
- **VTTablet**: Deployed alongside MySQL, handling connection pooling and query protection
- **Shard key**: `user_id` for user-owned data

**Memcached (Distributed Cache)**
Primary distributed in-memory key-value store for query caching, page caching, and metadata materialization. Single-digit millisecond access.

**Redis (Job Queue & Async Processing)**
Used for background job queue processing (Sidekiq-style workers), webhook delivery, email sends, payment retries, and inventory syncs. Each pod gets its own Redis node.

**Apache Kafka (Event Streaming)**
Internal communication backbone handling **66 million messages per second** at peak. Powers real-time pipelines for search indexing, analytics, and ML workflows. **400TB+** of CDC data flows through Kafka from MySQL binlogs via ~150 Debezium connectors.

**BigQuery (Analytics)**
Central data warehouse powering analytics, reporting, real-time sales insights, and recommendation engines.

_Sources:_
- _https://shopify.engineering/a-pods-architecture-to-allow-shopify-to-scale_
- _https://shopify.engineering/mysql-database-shard-balancing-terabyte-scale_
- _https://shopify.engineering/capturing-every-change-shopify-sharded-monolith_
- _https://shopify.engineering/horizontally-scaling-the-rails-backend-of-shop-app-with-vitess_
- _https://blog.bytebytego.com/p/how-shopify-manages-its-petabyte_

### Development Tools and Platforms

**Shopify CLI (`@shopify/cli`)**
Node.js-based command-line interface for theme development:
- `shopify theme dev` -- Local development server (proxy to real Shopify store with hot reload)
- `shopify theme push` -- Upload theme files to a store
- `shopify theme pull` -- Download theme files
- `shopify theme check` -- Lint and validate theme code (Theme Check)
- `shopify theme publish` -- Make a theme live

**Dev Server Architecture**: Creates a temporary development theme, uploads local files, starts local proxy at `http://127.0.0.1:9292`, watches for file changes and syncs automatically.

**CI/CD Pipeline**
- **BuildKite**: CI platform with hundreds of parallel workers
- **ShipIt**: Custom deployment orchestration (Kubernetes, Capistrano, RubyGems)
- **kubernetes-deploy**: Open-source Kubernetes deployment tooling built by Shopify
- **Graphite**: PR stacking and merge queues
- Canary deployments and feature flags for safe rollouts

**Theme Inspector for Chrome**
Flame graph visualization of Liquid rendering performance on live storefronts.

_Sources:_
- _https://shopify.dev/docs/storefronts/themes/tools/cli_
- _https://shopify.dev/docs/api/shopify-cli/theme/theme-dev_
- _https://shopify.engineering/bfcm-readiness-2025_

### Cloud Infrastructure and Deployment

**Google Cloud Platform (100%)**
Shopify runs entirely on GCP after migrating from 12 years of self-hosted data centers:
- **Google Kubernetes Engine (GKE)**: All container orchestration; 400+ production services consolidated via custom PaaS
- **BigQuery**: Central data warehouse
- **Apache Beam on Dataflow**: Large data processing

**CDN: Dual-Layer Strategy**
- **Cloudflare**: Primary CDN and edge security for storefront delivery (Cloudflare for Platforms customer)
- **Fastly**: Powers `cdn.shopify.com` for static asset delivery (images, CSS, JS, fonts)
- Assets automatically: minified, Brotli/gzip compressed, served over HTTP/3 with TLS 1.3
- Browser caching set to 1 year for static assets
- **200+ edge locations** globally; 70-80% edge delivery for user-facing traffic

**Oxygen (Edge Hosting for Hydrogen)**
Built on **Cloudflare Workers for Platforms** with a two-tier worker architecture:
- Gateway Worker: validates authorization, routes to correct Storefront Worker
- Storefront Worker: executes Hydrogen React code, SSR, returns HTML

**Shopify Functions**
Serverless **WebAssembly modules** for custom business logic (discounts, shipping, checkout). Replaced Shopify Scripts on August 13, 2024.

_Sources:_
- _https://shopify.engineering/shopify-infrastructure-collaboration-with-google_
- _https://speedboostr.com/shopify-cdn-and-edge-computing-optimizing-global-performance/_
- _https://www.cloudflare.com/case-studies/shopify/_
- _https://shopify.engineering/how-we-built-oxygen_

### Technology Adoption Trends

**Migration Patterns:**
- Polaris React -> Polaris Web Components (deprecated Oct 2025)
- REST Admin API -> GraphQL Admin API (REST product endpoints deprecated Oct 2024)
- Shopify Scripts -> Shopify Functions (WebAssembly, August 2024)
- Liquid templates -> JSON templates (Online Store 2.0)
- Monolith rendering -> Storefront Renderer (SFR) extraction (4-6x faster)
- Self-hosted data centers -> Google Cloud Platform (complete)

**Emerging Technologies:**
- YJIT (Rust-based Ruby JIT compiler merged into CRuby)
- Liquid-C bytecode VM (compiling Liquid to bytecode for C VM execution)
- WebAssembly for Shopify Functions
- Cloudflare Workers for Platforms (Oxygen)
- Web Components (Polaris, Dawn theme)

**Scale Metrics (BFCM 2024):**
- 173 billion requests processed
- 284 million requests per minute at peak
- 12 terabytes of traffic per minute through edge
- 100+ pods in operation
- $11.5 billion in sales over four days
- 99.9% uptime

_Sources:_
- _https://shopify.dev/changelog/redesign-of-shopify-theme-editor-built-in-react_
- _https://shopify.engineering/bfcm-readiness-2025_
- _https://shopify.dev/changelog/introducing-theme-and-theme-file-management-in-the-admin-graphql-api_

### Consolidated Technology Stack Summary

| Layer | Technology | Details |
|---|---|---|
| **Backend Runtime** | Ruby on Rails | 2.8M+ lines, modular monolith, Rails Engines |
| **JIT Compiler** | YJIT (Rust) | 10-15% speedup on production workloads |
| **Type Checking** | Sorbet | Static Ruby type checker for interface contracts |
| **Dependency Enforcement** | Packwerk | Static constant reference analyzer |
| **Template Engine** | Liquid (Ruby) + Liquid-C (C) | Two-phase parse/render, bytecode VM |
| **Storefront Renderer** | Ruby (SFR) | Separate app, 4-6x faster than legacy |
| **Admin Frontend** | React + TypeScript | GraphQL data layer, Remix framework |
| **Design System** | Polaris Web Components | Replaced Polaris React (deprecated Oct 2025) |
| **Theme Editor** | React (iframe + sidebar) | Live preview, event-driven section updates |
| **Primary Database** | MySQL | Petabyte-scale, sharded via pods architecture |
| **Database Proxy** | Vitess | VTGate + VTTablet for Shop app |
| **Caching** | Memcached + Redis | 5-layer hierarchy in SFR |
| **Messaging** | Apache Kafka | 66M messages/second peak |
| **Container Orchestration** | Docker + Kubernetes (GKE) | Google Kubernetes Engine |
| **Edge/Load Balancing** | Nginx + OpenResty + Lua | Sorting Hat request routing |
| **CDN** | Cloudflare + Fastly | Dual-layer: storefront + static assets |
| **Edge Hosting** | Oxygen (Cloudflare Workers) | For Hydrogen headless storefronts |
| **Serverless** | Shopify Functions (WebAssembly) | Custom business logic |
| **CI/CD** | BuildKite + ShipIt | Canary deploys, feature flags |
| **APIs** | GraphQL + REST + gRPC | GraphQL (public), gRPC (internal) |
| **Analytics** | BigQuery | Offline large-scale querying |
| **Theme Language** | Liquid + JSON + CSS + JS | OS 2.0 JSON templates with section schemas |

<!-- Content will be appended sequentially through research workflow steps -->
