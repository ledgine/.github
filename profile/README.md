<div align="left">

# Ledgine

**One ledger for what you hold. One engine for what you run.**

Ledgine is an operations platform for inventory, procurement, asset management, configuration management, service tickets and enterprise resource planning. Every record lives in one shared model, and every change is written to a ledger that is versioned, attributable and reversible. An engine on top of that ledger orchestrates the systems you already run, so a purchase can become stock, an asset, a contract and a ticket without anyone copying data between tools. Everything is reached through one API, and the same API serves the web app, a command-line client, an MCP server for AI agents, and native Mac and Windows apps.

**In early development.** Some application and client repositories require access. The Docker Compose stack, Terraform modules and organization documentation are public.

</div>

## The name

Ledgine joins "ledger" and "engine", and is pronounced "legend" (LEJ-ənd). The ledger is the record: every asset, purchase, relationship and change, kept as history you can read and verify. The engine is what acts on it: workflows, approvals and integrations that move work between systems. The name also echoes the Latin *legenda*, "things to be read": records that stay legible and connected.

## Modules

| Module | What it covers | Status |
| --- | --- | --- |
| Inventory | Counted stock, consumables, stores, locations and loans | Implemented |
| Assets (ITAM) | Devices, licences, assignment, lifecycle, warranties, leases and audits | Implemented, with audits and leases in progress |
| CMDB | Servers, networks, applications, and the relationships and dependencies between them | Implemented, with placement and port tracing in progress |
| Procurement | Requests, approvals, purchase orders, budgets and receiving | Specified, in progress |
| ERP | Contracts, financial records and the commercial backbone behind purchasing | Specified, in progress |
| Tickets and service | Requests and changes tied to the assets and services they affect | Planned |

## What makes it different

1. **A ledger of every change.** Each write commits the new state and an immutable event in the same transaction. History is versioned, attributable (who, when, why) and reversible, and it can rebuild current state.
2. **One engine orchestrating other systems.** Integrations are adapters that use the public API, with stable identities and explicit authority over each field. Ledgine coordinates the systems you keep instead of demanding a rip-and-replace.
3. **API-first, with every client on one contract.** The web app, CLI, MCP server and native Mac and Windows apps share one set of permissions and rules. No client has private server logic.
4. **Open and self-hostable.** Run it with Docker Compose, or deploy to Azure or AWS with the Terraform modules.
5. **Access you can inspect.** Permissions are enforced in the API, and anyone can ask who has access to a record and why.

## Who it is for

IT and infrastructure teams, asset and inventory managers, procurement and finance staff, and platform engineers who run several systems that disagree with each other. Also teams that want agents and scripts to work against the same records and permissions as people.

## How Ledgine relates to other tools

Ledgine covers ground that several established open-source projects cover individually. This is an orientation, not a ranking, and it compares scope and design rather than maturity: Ledgine is in early development. Check each project's own documentation for current detail.

| | Ledgine | Snipe-IT | NetBox | ERPNext |
| --- | --- | --- | --- | --- |
| Primary focus | Shared ledger and orchestration across inventory, assets, CMDB, procurement, tickets and ERP | IT asset management: assignment, checkout, licences, accessories, consumables, audits | Network source of truth: IPAM, DCIM, racks, devices, cabling | ERP: accounting, stock, buying, selling, manufacturing, HR, projects |
| Change history | Event ledger written in the same transaction as every change | Activity log per record | Change log per object | Version and audit trail per document |
| Integration model | Public API, adapters with explicit field authority, MCP server, CLI | REST API | REST and GraphQL API, webhooks | REST API, hooks |
| Licence | AGPL-3.0, commercial licence available | AGPL-3.0 | Apache-2.0 | GPL-3.0 |

Where they overlap, they are usually complementary. A team that already runs one of them can keep it: Ledgine is built to read from other systems and reconcile against them while keeping their identities, and `ledgine-api` includes an importer for Snipe-IT exports. Product names belong to their owners, and Ledgine is not affiliated with or endorsed by them.

## Get started

- Run the whole stack on one machine with [selfhosted-docker-ledgine](https://github.com/ledgine/selfhosted-docker-ledgine).
- Read the [platform architecture](../ARCHITECTURE.md) and the [repository wiki](../wiki/README.md).
- Contribute: see [CONTRIBUTING](../CONTRIBUTING.md) and the [code of conduct](../CODE_OF_CONDUCT.md).

## Product scope

Ledgine is being built as a complete operations platform, beginning with infrastructure inventory and asset management. The scope includes the operational workflows of an established asset system alongside detailed networking and server inventory. Features below are the product direction; early development does not mean every subsystem is available yet.

- **Devices and asset management**: computers, phones, printers, accessories, components and licence seats, with assignment, checkout and checkin, audits, maintenance, files and labels
- **Networking**: ONTs, wall jacks, patch panels, switches and Wi-Fi access points, including ceiling-mounted equipment. Named ports and their connections make a path traceable through the physical network
- **Servers and services**: physical servers, hypervisors, VMs and cloud instances, with compute and storage details, host/guest relationships, ownership, backup and monitoring context, and application dependencies
- **Physical inventory**: buildings, rooms, communications closets, racks and placements, connected through floor plans and rack elevations. Explicit asset locations determine placement, even when a device name reflects an old location; updated plans and incomplete mappings need clear review paths
- **Lifecycle and support**: purchases, warranties, leases, support and end-of-life dates, with firmware information for network equipment and renewal records for websites, certificates and contracts
- **Stock, procurement and stores**: counted consumables, supplier catalogs, requisitions, purchase orders and budgets, with departmental stores and loans on the same engine
- **Controlled visibility**: departmental inventories and role-based access, with sensitive topology protected across maps, relationships, search, exports and the API
- **Trustworthy records**: an event for every change, clear data provenance and freshness, and migration tools that reconcile missing assets and conflicting facts

Assets are received, assigned, moved, loaned, counted, renewed and retired through the same API. History records who changed what, when and why.

## Architecture

Read the [platform architecture and delivery plan](../ARCHITECTURE.md) for the
shared foundation, business modules, workspace boundaries, products, clients and
deployment responsibilities across Ledgine. It distinguishes current foundations
from planned capabilities and proposed terminology.

Ledgine is an API-first operations platform built around a shared model of assets, stock, locations, people, and relationships. Web, native apps, integrations, and agents use the same contract, permissions, and business rules.

The backend is modular: inventory, infrastructure, lending, stock, procurement, contracts, and stores build on the same foundation. These are connected parts of one platform, rather than separate inventories that need reconciling.

```mermaid
flowchart TB
    Clients["Web · native apps · CLI · agents"]
    Adapters["External integration adapters"]
    Identity["OpenID Connect provider"]

    subgraph Ledgine["Ledgine platform"]
        API["Versioned API contract<br/>Authentication · domain permissions · validation"]

        Model["Shared inventory model<br/>Classes · assets · stock · people · locations"]

        Relationships["Relationships and placement<br/>Connections · dependencies · hosts · racks · floor plans"]

        Workflows["Operational and commercial workflows<br/>Loans · audits · maintenance<br/>Purchasing · contracts · stores"]

        History["Transactional write layer<br/>Current state and immutable events"]

        Workers["Background workers — planned<br/>Renewals · notifications · webhooks"]
    end

    DB[("PostgreSQL<br/>Records · relationships · event history")]
    Files["File storage — planned<br/>Attachments · documents · floor plans"]
    Analytics["External analytics consumers — planned"]

    Clients --> API
    Adapters --> API
    Identity -. authentication .-> API
    API --> Model
    API --> Relationships
    API --> Workflows
    Model --> History
    Relationships --> History
    Workflows --> History
    History --> DB
    Workflows -. asynchronous work .-> Workers
    API -. authorized file access .-> Files
    API -. read-only datasets .-> Analytics
```

**A shared model, many views.** An asset's assignment, physical location, network connections, hosted applications, and commercial history belong to the same record. Tables, floor plans, rack elevations, and dependency maps expose different parts of that model. Relationships live in PostgreSQL alongside the assets they connect.

**History is part of every write.** Changes to current state and their immutable events commit in the same database transaction. The event log can rebuild the current-state tables, making history verifiable rather than an activity feed maintained separately.

**Permissions live in the API.** Department domains define ownership and access boundaries. Every client and integration passes through those checks; visibility must carry through searches, relationships, maps, and exports.

**Integrations stay outside the core.** External adapters translate telemetry, monitoring, supplier, finance, and ticketing data into the public API. Ledgine owns operational records and workflows; analytical consumers receive read-only datasets.

**One application architecture across deployment targets.** Docker Compose is the working self-hosted stack. Azure and AWS are planned Terraform-managed targets using the same application containers, with storage and background processing designed to work across all three.

The core API, permissions, inventory, stock, loans, relationships, event replay, and web app are implemented. Commercial workflows, background workers, general attachment storage, floor-plan editing, and complete native and agent clients remain in development or planning.

## Repositories

| | Repo | Stack | License | |
|---|---|---|---|---|
| Server | `ledgine-api` | Python · FastAPI | AGPL-3.0 | The API core and its OpenAPI contract |
| Server | `ledgine-app-web` | TypeScript · Next.js | AGPL-3.0 | Web app for staff and the stores |
| App | `ledgine-app-swift` | Swift · SwiftUI | MIT | Ledgine for Mac |
| App | `ledgine-app-csharp` | C# · WinUI | MIT | Ledgine for Windows |
| Tooling | `ledgine-mcp` | Python · FastMCP | AGPL-3.0 | Your inventory for AI agents |
| Tooling | `ledgine-cli` | Python | AGPL-3.0 | Operator commands over the Ledgine API |
| Deploy | [terraform-azurerm-ledgine](https://github.com/ledgine/terraform-azurerm-ledgine) | HCL | MIT | Azure infrastructure module |
| Deploy | [terraform-aws-ledgine](https://github.com/ledgine/terraform-aws-ledgine) | HCL | MIT | AWS infrastructure module |
| Deploy | [selfhosted-docker-ledgine](https://github.com/ledgine/selfhosted-docker-ledgine) | Docker | MIT | Compose stack for one server |

## Open core

The **server** (API and web app), **MCP server**, and **CLI** use **AGPL-3.0**. The **native apps**, **Terraform modules**, and **Docker Compose stack** use **MIT**. A separate commercial license is available for organizations whose policies do not permit AGPL.

## Project documentation

[Repository wiki index](../wiki/README.md) links the API, clients and deployment guides.
