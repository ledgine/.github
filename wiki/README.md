# Ledgine project wiki

Ledgine connects operational inventory through one programming interface and shared record model.
This repository owns the [platform architecture and delivery plan](../ARCHITECTURE.md),
organization profile and brand assets. Product implementation and development
guidance live with each component.

## Repository guides

| Component | Wiki |
| --- | --- |
| Programming interface | [ledgine-api](https://github.com/ledgine/ledgine-api/tree/main/wiki) |
| Web app | [ledgine-app-web](https://github.com/ledgine/ledgine-app-web/tree/main/wiki) |
| Assistant connector | [ledgine-mcp](https://github.com/ledgine/ledgine-mcp/tree/main/wiki) |
| Command-line tool | [ledgine-cli](https://github.com/ledgine/ledgine-cli#readme) |
| Swift client | [ledgine-app-swift](https://github.com/ledgine/ledgine-app-swift/tree/main/wiki) |
| Windows client | [ledgine-app-csharp](https://github.com/ledgine/ledgine-app-csharp/tree/main/wiki) |
| Amazon Web Services Terraform | [terraform-aws-ledgine](https://github.com/ledgine/terraform-aws-ledgine/tree/main/wiki) |
| Azure Terraform | [terraform-azurerm-ledgine](https://github.com/ledgine/terraform-azurerm-ledgine/tree/main/wiki) |
| Self-hosted Docker | [selfhosted-docker-ledgine](https://github.com/ledgine/selfhosted-docker-ledgine/tree/main/wiki) |

Repository links follow the access rules of the corresponding project. A component's current source and acceptance checks establish implemented behavior; roadmap descriptions remain plans until delivered.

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
