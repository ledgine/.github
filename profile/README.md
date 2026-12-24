<div align="left">

# Ledgine

Inventory, procurement, assets management, configuration management database, and enterprise resource plan

**One ledger for what you hold. One engine for what you run.**

Ledgine, ledger + engine, is pronounced "legend". It is an operations platform for inventory, procurement, information technology asset management (ITAM), configuration management database (CMDB), service tickets and enterprise resource planning (ERP). Every record lives in one shared model, and every change is written to a ledger that is versioned, attributable and reversible. An engine on top of that ledger orchestrates the systems you already run, so a purchase can become stock, an asset, a contract and a ticket without anyone copying data between tools. Everything is reached through one programming interface (API), and the same interface serves the web app, a command-line tool (CLI), an assistant connector using the Model Context Protocol (MCP), and native Mac and Windows apps.

**In early development.** This organisation's documentation is public. The source is private for now; licensing is to be decided.

[ledgine.app](https://ledgine.app) · [Capabilities](https://ledgine.app/capabilities) · [Compare](https://ledgine.app/compare) · [Developers](https://ledgine.app/developers)

</div>

## The name

Ledgine joins "ledger" and "engine", and is pronounced "legend" (LEJ-ənd). The ledger is the record: every asset, purchase, relationship and change, kept as history you can read and verify. The engine is what acts on it: workflows, approvals and integrations that move work between systems. The name also echoes the Latin *legenda*, "things to be read": records that stay legible and connected.

## Capability areas

Each area has a page on the website that marks every feature as available, partial or on the roadmap.

| Area | What it covers | Where it stands |
| --- | --- | --- |
| [Inventory](https://ledgine.app/modules/inventory) | Counted stock, consumables, stores, locations and loans | Implemented |
| [Asset management](https://ledgine.app/capabilities/asset-management) | Devices, licences, assignment, lifecycle, warranties, leases and audits | Implemented, with depreciation and kits on the roadmap |
| [Configuration management](https://ledgine.app/capabilities/configuration-management) | Servers, networks, applications, racks, cables and the dependencies between them | Implemented for locations, racks, cables and relationships; network addresses are just beginning |
| [Procurement and enterprise resource planning](https://ledgine.app/capabilities/procurement-and-enterprise-planning) | Requests, approvals, purchase orders, receiving, invoices, contracts and renewals | Purchasing chain built; budgets partial; wider enterprise resource planning planned |
| [Service desk](https://ledgine.app/capabilities/service-desk) | Information technology service management (ITSM): change records, and service requests tied to the assets and services they affect | Change records built; service requests have a foundation |
| [Programming interface, command line and assistant connector](https://ledgine.app/capabilities/programming-interface) | One contract for the web app, scripts, the command-line tool and the assistant connector | Programming interface and web app implemented; the other clients are small today |

## What makes it different

1. **A ledger of every change.** Each write commits the new state and an immutable event in the same transaction. History is versioned, attributable (who, when, why) and reversible, and it can rebuild current state.
2. **One engine orchestrating other systems.** Integrations are adapters that use the public programming interface, with stable identities and explicit authority over each field. Ledgine coordinates the systems you keep instead of demanding a rip-and-replace.
3. **One programming interface, every client on one contract.** The web app, the command-line tool, the assistant connector and the native Mac and Windows apps share one set of permissions and rules. No client has private server logic.
4. **Self-hostable.** The source is private for now; licensing is to be decided. Run it with Docker Compose, or deploy to Azure or Amazon Web Services with the Terraform modules.
5. **Access you can inspect.** Permissions are enforced in the programming interface, and anyone can ask who has access to a record and why.

## Who it is for

Information technology and infrastructure teams, asset and inventory managers, procurement and finance staff, and platform engineers who run several systems that disagree with each other. Also teams that want automated assistants and scripts to work against the same records and permissions as people.

## How Ledgine relates to other tools

Ledgine covers ground that several established open-source projects cover individually. This is an orientation, not a ranking, and it compares scope and design rather than maturity: Ledgine is in early development. The [comparison page](https://ledgine.app/compare) goes area by area. Check each project's own documentation for current detail.

| | Ledgine | Snipe-IT | NetBox | ERPNext |
| --- | --- | --- | --- | --- |
| Primary focus | Shared ledger and orchestration across inventory, assets, configuration management, procurement, tickets and enterprise resource planning | Asset management: assignment, checkout, licences, accessories, consumables, audits | Network source of truth: internet protocol address management (IPAM), data centre infrastructure management (DCIM), racks, devices, cabling | Enterprise resource planning: accounting, stock, buying, selling, manufacturing, human resources, projects |
| Change history | Event ledger written in the same transaction as every change | Activity log per record | Change log per object | Version and audit trail per document |
| Integration model | Public programming interface, adapters with explicit field authority, an assistant connector and a command-line tool | Web programming interface | Web and GraphQL programming interfaces, webhooks | Web programming interface, hooks |
| Licence | To be decided; the source is private for now | GNU Affero General Public License, version 3 | Apache License, version 2.0 | GNU General Public License, version 3 |

Where they overlap, they are usually complementary. A team that already runs one of them can keep it: Ledgine is built to read from other systems and reconcile against them while keeping their identities, and `ledgine-api` includes an importer for Snipe-IT exports. Product names belong to their owners, and Ledgine is not affiliated with or endorsed by them.

## Get started

- Run the whole stack on one machine with `selfhosted-docker-ledgine` (private for now), or follow the [developer quickstart](https://ledgine.app/developers#quickstart).
- Read the [platform architecture](https://github.com/ledgine/.github/blob/main/ARCHITECTURE.md) and the [repository wiki](https://github.com/ledgine/.github/blob/main/wiki/README.md).
- Contribute: see [contributing guide](https://github.com/ledgine/.github/blob/main/CONTRIBUTING.md) and the [code of conduct](https://github.com/ledgine/.github/blob/main/CODE_OF_CONDUCT.md).

## Repositories

The repositories below are private for now, so they are named without links. Questions go to an issue in the [organisation repository](https://github.com/ledgine/.github/issues).

| Repository | Stack | What it is | Access |
|---|---|---|---|
| `selfhosted-docker-ledgine` | Docker | Compose stack for one server | Private |
| `terraform-azurerm-ledgine` | Terraform | Azure infrastructure module | Private |
| `terraform-aws-ledgine` | Terraform | Amazon Web Services infrastructure module | Private |
| `ledgine-website` | Astro | The website at ledgine.app | Private |
| `ledgine-api` | Python, FastAPI | The programming interface core and its OpenAPI contract | Private |
| `ledgine-app-web` | TypeScript, Next.js | Web app for staff and the stores | Private |
| `ledgine-cli` | Python | Operator commands over the programming interface | Private |
| `ledgine-mcp` | Python, FastMCP | Assistant connector using the Model Context Protocol | Private |
| `ledgine-app-swift` | Swift, SwiftUI | Ledgine for Mac (early) | Private |
| `ledgine-app-csharp` | C#, WinUI | Ledgine for Windows (early) | Private |

## Licensing

The source is private for now; licensing is to be decided.

## Project documentation

The [repository wiki index](https://github.com/ledgine/.github/blob/main/wiki/README.md) links the programming interface, client and deployment guides, and the [platform architecture and delivery plan](https://github.com/ledgine/.github/blob/main/ARCHITECTURE.md) distinguishes current foundations from planned capabilities.
