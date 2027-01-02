---
anonymous_access: false
api_key_in: []
api_specs:
- filename: oakallow-io-activity-api-openapi.yml
  format: yaml
  label: oakallow Activity API
  slug: oakallow-io-activity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-activity-api-openapi.yml
- filename: oakallow-io-approvals-api-openapi.yml
  format: yaml
  label: oakallow Approvals API
  slug: oakallow-io-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-approvals-api-openapi.yml
- filename: oakallow-io-billing-api-openapi.yml
  format: yaml
  label: oakallow Billing API
  slug: oakallow-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-billing-api-openapi.yml
- filename: oakallow-io-executions-api-openapi.yml
  format: yaml
  label: oakallow Executions API
  slug: oakallow-io-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-executions-api-openapi.yml
- filename: oakallow-io-internal-api-openapi.yml
  format: yaml
  label: oakallow Internal API
  slug: oakallow-io-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-internal-api-openapi.yml
- filename: oakallow-io-keyless-api-openapi.yml
  format: yaml
  label: oakallow Keyless API
  slug: oakallow-io-keyless-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-keyless-api-openapi.yml
- filename: oakallow-io-methods-api-openapi.yml
  format: yaml
  label: oakallow Methods API
  slug: oakallow-io-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-methods-api-openapi.yml
- filename: oakallow-io-oakguard-api-openapi.yml
  format: yaml
  label: oakallow Oak Guard API
  slug: oakallow-io-oakguard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-oakguard-api-openapi.yml
- filename: oakallow-io-organizations-api-openapi.yml
  format: yaml
  label: oakallow Organizations API
  slug: oakallow-io-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-organizations-api-openapi.yml
- filename: oakallow-io-partners-api-openapi.yml
  format: yaml
  label: oakallow Partners API
  slug: oakallow-io-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-partners-api-openapi.yml
- filename: oakallow-io-permissionrules-api-openapi.yml
  format: yaml
  label: oakallow Permission Rules API
  slug: oakallow-io-permissionrules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-permissionrules-api-openapi.yml
- filename: oakallow-io-permissions-api-openapi.yml
  format: yaml
  label: oakallow Permissions API
  slug: oakallow-io-permissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-permissions-api-openapi.yml
- filename: oakallow-io-resources-api-openapi.yml
  format: yaml
  label: oakallow Resources API
  slug: oakallow-io-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-resources-api-openapi.yml
- filename: oakallow-io-status-api-openapi.yml
  format: yaml
  label: oakallow Status API
  slug: oakallow-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-status-api-openapi.yml
- filename: oakallow-io-tenants-api-openapi.yml
  format: yaml
  label: oakallow Tenants API
  slug: oakallow-io-tenants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tenants-api-openapi.yml
- filename: oakallow-io-tokens-api-openapi.yml
  format: yaml
  label: oakallow Tokens API
  slug: oakallow-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tokens-api-openapi.yml
- filename: oakallow-io-tools-api-openapi.yml
  format: yaml
  label: oakallow Tools API
  slug: oakallow-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oakallow-io/openapi/oakallow-io-tools-api-openapi.yml
auth_types: []
description: oakallow authenticates REST calls with tiered API keys in the X-API-Key header (standard, management, billing), keyless 15-minute workload JWTs from POST /oauth/workload-token, partner authority tokens, and an OAuth 2.1 authorization server for the remote MCP connector.
kind: authentication
layout: security
mechanism_count: 6
method: searched
name: oakallow Authentication
name_suffix: Authentication
oauth_flows: []
overview: oakallow declares 6 security scheme(s) across its OpenAPI definitions.
provider_name: oakallow
provider_slug: oakallow-io
scheme_count: 6
schemes:
- description: Standard runtime API key for billable permission checks, token minting, approval workflows and execution logging.
  header: X-API-Key
  in: header
  name: ApiKeyCustomer (standard key)
  prefix: oak_live_
  type: apiKey
- description: Free management key for setup and configuration (organizations, tenants, tools, permission rules, methods, resources). All keys share the oak_live_ prefix; the key record's tier decides which routes it can access.
  header: X-API-Key
  in: header
  name: ApiKeyManagement (management key)
  prefix: oak_live_
  type: apiKey
- description: Read-only, accepted only by /v1/billing/*. Always expires (30 to 365 days), can be limited to IP addresses. Also accepted as Authorization Bearer.
  header: X-API-Key
  in: header
  name: ApiKeyBilling (billing key)
  prefix: oak_bill_
  type: apiKey
- bearerFormat: JWT
  description: 15-minute oakallow token from POST /oauth/workload-token via OAuth token exchange (GitHub Actions, Kubernetes, Google Cloud, Azure, Vercel identity tokens) or a key-pair client assertion. Not accepted on /v1/billing/* or /mcp.
  grant_types:
  - urn:ietf:params:oauth:grant-type:token-exchange
  name: WorkloadToken (keyless access)
  scheme: bearer
  token_url: https://api.oakallow.io/oauth/workload-token
  type: http
- bearerFormat: JWT
  description: A verified partner's 15-minute token from POST /oauth/workload-token for a trusted workload on an authority (client_id oak_authwl_...); accepted only by /partner/v1/* and, with authority.oakguard, the oakGuard routes.
  name: AuthorityToken (verified partner)
  scheme: bearer
  type: http
- authorize_url: https://api.oakallow.io/authorize
  description: oakallow hosts a self-contained OAuth 2.1 authorization server for its MCP connector at https://api.oakallow.io/mcp.
  flows:
  - authorization_code
  - refresh_token
  name: OAuth 2.1 (MCP connector)
  scopes:
  - mcp:read
  type: oauth2
slug: oakallow-io-authentication
source_filename: oakallow-io-authentication.yml
source_heading: Authentication Profile
source_url: https://www.oakallow.com/docs
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.oakallow.com/docs\nsources:\n- https://www.oakallow.com/docs\n- https://www.oakallow.com/docs/oauth\n- https://www.oakallow.com/llms-full.txt\n- openapi/oakallow-io-openapi.yml\ndocs: https://www.oakallow.com/docs/oauth\ndescription: oakallow authenticates REST calls with tiered API keys in the X-API-Key header (standard, management, billing),\n  keyless 15-minute workload JWTs from POST /oauth/workload-token, partner authority tokens, and an OAuth 2.1 authorization\n  server for the remote MCP connector.\nschemes:\n- type: apiKey\n  name: ApiKeyCustomer (standard key)\n  in: header\n  header: X-API-Key\n  prefix: oak_live_\n  description: Standard runtime API key for billable permission checks, token minting, approval workflows and execution logging.\n- type: apiKey\n  name: ApiKeyManagement (management key)\n  in: header\n  header: X-API-Key\n  prefix: oak_live_\n  description: Free management key for setup and\
  \ configuration (organizations, tenants, tools, permission rules, methods, resources).\n    All keys share the oak_live_ prefix; the key record's tier decides which routes it can access.\n- type: apiKey\n  name: ApiKeyBilling (billing key)\n  in: header\n  header: X-API-Key\n  prefix: oak_bill_\n  description: Read-only, accepted only by /v1/billing/*. Always expires (30 to 365 days), can be limited to IP addresses. Also\n    accepted as Authorization Bearer.\n- type: http\n  scheme: bearer\n  bearerFormat: JWT\n  name: WorkloadToken (keyless access)\n  description: 15-minute oakallow token from POST /oauth/workload-token via OAuth token exchange (GitHub Actions, Kubernetes,\n    Google Cloud, Azure, Vercel identity tokens) or a key-pair client assertion. Not accepted on /v1/billing/* or /mcp.\n  token_url: https://api.oakallow.io/oauth/workload-token\n  grant_types:\n  - urn:ietf:params:oauth:grant-type:token-exchange\n- type: http\n  scheme: bearer\n  bearerFormat: JWT\n  name: AuthorityToken\
  \ (verified partner)\n  description: A verified partner's 15-minute token from POST /oauth/workload-token for a trusted workload on an authority\n    (client_id oak_authwl_...); accepted only by /partner/v1/* and, with authority.oakguard, the oakGuard routes.\n- type: oauth2\n  name: OAuth 2.1 (MCP connector)\n  description: oakallow hosts a self-contained OAuth 2.1 authorization server for its MCP connector at https://api.oakallow.io/mcp.\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://api.oakallow.io/authorize\n  scopes:\n  - mcp:read\n"
source_yaml_url: https://artifacts.apis.io/oakallow-io/authentication/oakallow-io-authentication.yml
summary_line: 6 schemes
tags:
- Company
- AI Agents
- Agent Security
- MCP
- Approvals
- Human-in-the-loop
- Authorization
- Audit
---
