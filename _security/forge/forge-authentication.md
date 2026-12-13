---
anonymous_access: false
api_key_in: []
api_specs:
- filename: forge-approvals-api-openapi.yml
  format: yaml
  label: Forge Approvals API
  slug: forge-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-approvals-api-openapi.yml
- filename: forge-audit-api-openapi.yml
  format: yaml
  label: Forge Audit API
  slug: forge-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-audit-api-openapi.yml
- filename: forge-capabilities-api-openapi.yml
  format: yaml
  label: Forge Capabilities API
  slug: forge-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-capabilities-api-openapi.yml
- filename: forge-compliance-api-openapi.yml
  format: yaml
  label: Forge Compliance API
  slug: forge-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-compliance-api-openapi.yml
- filename: forge-findings-api-openapi.yml
  format: yaml
  label: Forge Findings API
  slug: forge-findings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-findings-api-openapi.yml
- filename: forge-fleet-api-openapi.yml
  format: yaml
  label: Forge Fleet API
  slug: forge-fleet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-fleet-api-openapi.yml
- filename: forge-governance-api-openapi.yml
  format: yaml
  label: Forge Governance API
  slug: forge-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-governance-api-openapi.yml
- filename: forge-inventory-api-openapi.yml
  format: yaml
  label: Forge Inventory API
  slug: forge-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-inventory-api-openapi.yml
- filename: forge-investigation-api-openapi.yml
  format: yaml
  label: Forge Investigation API
  slug: forge-investigation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-investigation-api-openapi.yml
- filename: forge-managed-config-api-openapi.yml
  format: yaml
  label: Forge Managed Config API
  slug: forge-managed-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-managed-config-api-openapi.yml
- filename: forge-mcp-api-openapi.yml
  format: yaml
  label: Forge MCP API
  slug: forge-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-mcp-api-openapi.yml
- filename: forge-mcp-registry-api-openapi.yml
  format: yaml
  label: Forge MCP Registry API
  slug: forge-mcp-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-mcp-registry-api-openapi.yml
- filename: forge-native-canary-api-openapi.yml
  format: yaml
  label: Forge Native Canary API
  slug: forge-native-canary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-native-canary-api-openapi.yml
- filename: forge-operations-api-openapi.yml
  format: yaml
  label: Forge Operations API
  slug: forge-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-operations-api-openapi.yml
- filename: forge-policies-api-openapi.yml
  format: yaml
  label: Forge Policies API
  slug: forge-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-policies-api-openapi.yml
- filename: forge-resources-api-openapi.yml
  format: yaml
  label: Forge Resources API
  slug: forge-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-resources-api-openapi.yml
- filename: forge-service-accounts-api-openapi.yml
  format: yaml
  label: Forge Service Accounts API
  slug: forge-service-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-service-accounts-api-openapi.yml
- filename: forge-settings-api-openapi.yml
  format: yaml
  label: Forge Settings API
  slug: forge-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forge/openapi/forge-settings-api-openapi.yml
auth_types: []
description: Authentication methods for Forge as described in the provided documentation pages.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Forge Authentication
name_suffix: Authentication
oauth_flows: []
overview: Forge declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Forge
provider_slug: forge
scheme_count: 3
schemes:
- evidence: 'Gateway key in `Authorization: Bearer` or the client''s supported API-key header'
  header: Authorization
  how_to_obtain: Create a gateway key in the Forge console under Gateway → configure a provider and an active access profile, then copy the shown key.
  location: header
  name: Gateway key
  type: http-bearer
- evidence: 'OAuth access token in `Authorization: Bearer`'
  header: Authorization
  how_to_obtain: Use the interactive sign‑in flow configured in Forge (authorization‑code flow with PKCE) to obtain an access token.
  location: header
  name: Organization sign‑in
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: http-bearer
- evidence: Enter a Forge service-account token or delegated OAuth access token.
  header: Authorization
  how_to_obtain: Generate a Forge service‑account token or delegated OAuth access token as described in the Forge API documentation.
  location: header
  name: Service‑account bearer
  type: http-bearer
slug: forge-authentication
source_filename: forge-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.forge.ai/secure/gateway-authentication.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.forge.ai/secure/gateway-authentication.md\nsources:\n- https://docs.forge.ai/secure/gateway-authentication.md\n- https://docs.forge.ai/api-reference/mcp-registry/discover-mcp-registry-oauth.md\n- https://docs.forge.ai/api-reference/mcp-registry/register-mcp-registry-upstream-oauth.md\n- https://docs.forge.ai/resources/credentials-and-identity.md\ndescription: Authentication methods for Forge as described in the provided documentation pages.\nschemes:\n- type: http-bearer\n  name: Gateway key\n  evidence: 'Gateway key in `Authorization: Bearer` or the client''s supported API-key header'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a gateway key in the Forge console under Gateway → configure a provider and an active access profile, then copy the shown\n    key.\n- type: http-bearer\n  name: Organization sign‑in\n  evidence: 'OAuth access token\
  \ in `Authorization: Bearer`'\n  location: header\n  header: Authorization\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  how_to_obtain: Use the interactive sign‑in flow configured in Forge (authorization‑code flow with PKCE) to obtain an access token.\n- type: http-bearer\n  name: Service‑account bearer\n  evidence: Enter a Forge service-account token or delegated OAuth access token.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a Forge service‑account token or delegated OAuth access token as described in the Forge API documentation.\ndocs: https://docs.forge.ai/secure/gateway-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/forge/authentication/forge-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- Governance
- Security
- Enterprise
- Agents
---
