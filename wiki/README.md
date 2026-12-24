# Ledgine project wiki

Ledgine connects operational inventory through one programming interface and shared record model.
This repository owns the [platform architecture and delivery plan](../ARCHITECTURE.md),
organization profile and brand assets. Product implementation and development
guidance live with each component.

## Repository guides

| Component | Repository |
| --- | --- |
| Programming interface | `ledgine-api` |
| Web app | `ledgine-app-web` |
| Assistant connector | `ledgine-mcp` |
| Command-line tool | `ledgine-cli` |
| Swift client | `ledgine-app-swift` |
| Windows client | `ledgine-app-csharp` |
| Amazon Web Services Terraform | `terraform-aws-ledgine` |
| Azure Terraform | `terraform-azurerm-ledgine` |
| Self-hosted Docker | `selfhosted-docker-ledgine` |

The component repositories are private for now, so they are named without links and their guides need access. A component's current source and acceptance checks establish implemented behavior; roadmap descriptions remain plans until delivered.

## Product architecture

The programming interface owns records, Domain authorization and transactional event history. Web, native and assistant-connector clients use that contract. Infrastructure repositories provide deployment components and the Docker stack composes application services for self-hosting.

The [organization profile](../profile/README.md) introduces the product. [Brand assets](../branding) contain the shared marks. Keep brand files here and link them from component documentation instead of creating competing copies.

## Documentation conventions

Use the [architecture vocabulary](../ARCHITECTURE.md#2-four-concepts): modules own
business capabilities; products assemble experiences; collections organize
navigation. Workspace is proposed vocabulary for the existing Domain permission
boundary, not an approved rename of the programming interface or the database. Distinguish those concepts from
persisted classes. Describe implemented behavior in the present tense; link issues
and roadmap pages for planned work.

Each repository's wiki is versioned under its wiki directory and reviewed with the source. Update the existing authoritative page when behavior changes, keep commands copyable and use fictional examples. Deployment-specific inventories, credentials and operational procedures stay with the deployment owner.
