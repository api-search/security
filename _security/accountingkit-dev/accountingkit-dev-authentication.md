---
anonymous_access: false
api_key_in: []
api_specs:
- filename: accountingkit-dev-attachments-api-openapi.yml
  format: yaml
  label: AccountingKit Attachments API
  slug: accountingkit-dev-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-attachments-api-openapi.yml
- filename: accountingkit-dev-authentication-api-openapi.yml
  format: yaml
  label: AccountingKit Authentication API
  slug: accountingkit-dev-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-authentication-api-openapi.yml
- filename: accountingkit-dev-automations-api-openapi.yml
  format: yaml
  label: AccountingKit Automations API
  slug: accountingkit-dev-automations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-automations-api-openapi.yml
- filename: accountingkit-dev-connections-api-openapi.yml
  format: yaml
  label: AccountingKit Connections API
  slug: accountingkit-dev-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-connections-api-openapi.yml
- filename: accountingkit-dev-health-api-openapi.yml
  format: yaml
  label: AccountingKit Health API
  slug: accountingkit-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-health-api-openapi.yml
- filename: accountingkit-dev-mcp-api-openapi.yml
  format: yaml
  label: AccountingKit MCP API
  slug: accountingkit-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-mcp-api-openapi.yml
- filename: accountingkit-dev-operations-api-openapi.yml
  format: yaml
  label: AccountingKit Operations API
  slug: accountingkit-dev-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-operations-api-openapi.yml
- filename: accountingkit-dev-provider-actions-api-openapi.yml
  format: yaml
  label: AccountingKit Provider Actions API
  slug: accountingkit-dev-provider-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-provider-actions-api-openapi.yml
- filename: accountingkit-dev-reports-api-openapi.yml
  format: yaml
  label: AccountingKit Reports API
  slug: accountingkit-dev-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-reports-api-openapi.yml
- filename: accountingkit-dev-resources-api-openapi.yml
  format: yaml
  label: AccountingKit Resources API
  slug: accountingkit-dev-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-resources-api-openapi.yml
- filename: accountingkit-dev-webhooks-api-openapi.yml
  format: yaml
  label: AccountingKit Webhooks API
  slug: accountingkit-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/accountingkit-dev/openapi/accountingkit-dev-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: AccountingKit Authentication
name_suffix: Authentication
oauth_flows: []
overview: AccountingKit secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: AccountingKit
provider_slug: accountingkit-dev
scheme_count: 3
schemes:
- description: Create an environment-scoped key at https://app.accountingkit.dev/auth/login?ak_surface=openapi (acct_test_... for test or acct_live_... for live). See https://accountingkit.dev/auth.md. Browser sessions and connection MCP tokens cannot authenticate /v1 requests.
  header: 'Authorization: Bearer <api-key>'
  key_prefixes:
  - acct_test_
  - acct_live_
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/accountingkit-dev-openapi.yml
  storage: Keys stored only as peppered HMAC-SHA256 digests; revocable (docs/security).
  type: http
- description: Connection-scoped MCP bearer token issued by createConnectionMcpToken; defaults to read_only. Cannot authenticate /v1.
  name: mcp-connection-token
  scheme: bearer
  sources:
  - https://docs.accountingkit.dev/docs/mcp
  surface: https://api.accountingkit.dev/mcp/connections/{connection_id}
  type: http
- description: OAuth for MCP clients supporting client ID metadata documents (CIMD) or dynamic client registration (DCR); owner/admin approves in the browser.
  name: mcp-agent-oauth
  sources:
  - https://docs.accountingkit.dev/docs/mcp
  surface: https://api.accountingkit.dev/mcp/agent
  type: oauth2
slug: accountingkit-dev-authentication
source_filename: accountingkit-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.accountingkit.dev/docs/api-reference\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Create an environment-scoped key at https://app.accountingkit.dev/auth/login?ak_surface=openapi (acct_test_...\n    for test or acct_live_... for live). See https://accountingkit.dev/auth.md. Browser sessions and connection\n    MCP tokens cannot authenticate /v1 requests.\n  sources:\n  - openapi/accountingkit-dev-openapi.yml\n  key_prefixes:\n  - acct_test_\n  - acct_live_\n  header: 'Authorization: Bearer <api-key>'\n  storage: Keys stored only as peppered HMAC-SHA256 digests; revocable (docs/security).\n- name: mcp-connection-token\n  type: http\n  scheme: bearer\n  surface: https://api.accountingkit.dev/mcp/connections/{connection_id}\n  description: Connection-scoped MCP bearer token issued by createConnectionMcpToken; defaults to read_only. Cannot\n\
  \    authenticate /v1.\n  sources:\n  - https://docs.accountingkit.dev/docs/mcp\n- name: mcp-agent-oauth\n  type: oauth2\n  surface: https://api.accountingkit.dev/mcp/agent\n  description: OAuth for MCP clients supporting client ID metadata documents (CIMD) or dynamic client registration\n    (DCR); owner/admin approves in the browser.\n  sources:\n  - https://docs.accountingkit.dev/docs/mcp\ndocs: https://accountingkit.dev/auth.md\ndocs_also:\n- https://docs.accountingkit.dev/docs/api-reference\n- https://docs.accountingkit.dev/docs/security\n- https://docs.accountingkit.dev/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/accountingkit-dev/authentication/accountingkit-dev-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Accounting
- Unified API
- Invoicing
- MCP
- Financial Data
- Integration
- Software-as-a-Service
---
