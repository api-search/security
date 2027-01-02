---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usepakt-ai-api-keys-api-openapi.yml
  format: yaml
  label: Pakt Api Keys API
  slug: usepakt-ai-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-api-keys-api-openapi.yml
- filename: usepakt-ai-execution-completions-api-openapi.yml
  format: yaml
  label: Pakt Execution Completions API
  slug: usepakt-ai-execution-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-completions-api-openapi.yml
- filename: usepakt-ai-execution-context-api-openapi.yml
  format: yaml
  label: Pakt Execution Context API
  slug: usepakt-ai-execution-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-context-api-openapi.yml
- filename: usepakt-ai-execution-proposals-api-openapi.yml
  format: yaml
  label: Pakt Execution Proposals API
  slug: usepakt-ai-execution-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-execution-proposals-api-openapi.yml
- filename: usepakt-ai-gateway-api-openapi.yml
  format: yaml
  label: Pakt Gateway API
  slug: usepakt-ai-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-gateway-api-openapi.yml
- filename: usepakt-ai-hyperliquid-api-openapi.yml
  format: yaml
  label: Pakt Hyperliquid API
  slug: usepakt-ai-hyperliquid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-hyperliquid-api-openapi.yml
- filename: usepakt-ai-pakt-drafts-api-openapi.yml
  format: yaml
  label: Pakt Pakt Drafts API
  slug: usepakt-ai-pakt-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakt-drafts-api-openapi.yml
- filename: usepakt-ai-pakt-templates-api-openapi.yml
  format: yaml
  label: Pakt Pakt Templates API
  slug: usepakt-ai-pakt-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakt-templates-api-openapi.yml
- filename: usepakt-ai-pakts-api-openapi.yml
  format: yaml
  label: Pakt Pakts API
  slug: usepakt-ai-pakts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-pakts-api-openapi.yml
- filename: usepakt-ai-polymarket-api-openapi.yml
  format: yaml
  label: Pakt Polymarket API
  slug: usepakt-ai-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-polymarket-api-openapi.yml
- filename: usepakt-ai-portfolio-api-openapi.yml
  format: yaml
  label: Pakt Portfolio API
  slug: usepakt-ai-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-portfolio-api-openapi.yml
- filename: usepakt-ai-service-budget-allowance-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Allowance API
  slug: usepakt-ai-service-budget-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-allowance-api-openapi.yml
- filename: usepakt-ai-service-budget-claims-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Claims API
  slug: usepakt-ai-service-budget-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-claims-api-openapi.yml
- filename: usepakt-ai-service-budget-settlements-api-openapi.yml
  format: yaml
  label: Pakt Service Budget Settlements API
  slug: usepakt-ai-service-budget-settlements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-service-budget-settlements-api-openapi.yml
- filename: usepakt-ai-yield-api-openapi.yml
  format: yaml
  label: Pakt Yield API
  slug: usepakt-ai-yield-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usepakt-ai/openapi/usepakt-ai-yield-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Pakt Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pakt secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Pakt
provider_slug: usepakt-ai
scheme_count: 3
schemes:
- bearerFormat: Pakt API key
  binding: API keys are account- and environment-bound, and every request reads the account's current access tier.
  failure_codes:
    '401': API key is missing, malformed, deleted, or for another environment.
    '403': The account's current tier does not permit the operation.
  issuance: Created from Dashboard -> account menu -> API keys; the secret is shown once and Pakt stores only its digest.
  key_prefix: pakt_sk_
  name: PaktApiKey
  revocation: Delete the key from the same dashboard page if it is exposed.
  scheme: bearer
  sources:
  - openapi/usepakt-ai-openapi.yml
  - https://usepakt.ai/docs/reference/http-api
  type: http
- bearerFormat: Privy access token
  description: Every operation also accepts the owner's signed-in dashboard session; the browser-authenticated /api/v1/api-keys routes are used by the dashboard. Agent integrations use a Pakt API key.
  name: PrivyBrowserToken
  scheme: bearer
  sources:
  - openapi/_original/usepakt-ai-openapi.json
  - https://usepakt.ai/docs/reference/http-api
  type: http
- applies_to: https://api.usepakt.ai/mcp
  description: Add the remote MCP server URL and complete the client's OAuth sign-in. Tokens are not to be copied into examples. All MCP clients can be cut off at once from Agent connections -> Disconnect all on the dashboard. Scopes are not published.
  name: MCP browser OAuth
  sources:
  - https://usepakt.ai/docs/reference
  - https://usepakt.ai/docs/guides/quickstart
  type: oauth2
slug: usepakt-ai-authentication
source_filename: usepakt-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://usepakt.ai/docs/reference/http-api\ndocs: https://usepakt.ai/docs/reference/http-api\nsummary:\n  types:\n  - http\n  - oauth2\n  note: The HTTP API takes an account API key as a Bearer credential; the MCP server at https://api.usepakt.ai/mcp uses browser OAuth sign-in. The OpenAPI document also declares PrivyBrowserToken (the owner's signed-in dashboard session).\nschemes:\n- name: PaktApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: Pakt API key\n  key_prefix: pakt_sk_\n  issuance: Created from Dashboard -> account menu -> API keys; the secret is shown once and Pakt stores only its digest.\n  binding: API keys are account- and environment-bound, and every request reads the account's current access tier.\n  revocation: Delete the key from the same dashboard page if it is exposed.\n  failure_codes:\n    '401': API key is missing, malformed, deleted, or for another environment.\n    '403': The account's current\
  \ tier does not permit the operation.\n  sources:\n  - openapi/usepakt-ai-openapi.yml\n  - https://usepakt.ai/docs/reference/http-api\n- name: PrivyBrowserToken\n  type: http\n  scheme: bearer\n  bearerFormat: Privy access token\n  description: Every operation also accepts the owner's signed-in dashboard session; the browser-authenticated /api/v1/api-keys routes are used by the dashboard. Agent integrations use a Pakt API key.\n  sources:\n  - openapi/_original/usepakt-ai-openapi.json\n  - https://usepakt.ai/docs/reference/http-api\n- name: MCP browser OAuth\n  type: oauth2\n  applies_to: https://api.usepakt.ai/mcp\n  description: Add the remote MCP server URL and complete the client's OAuth sign-in. Tokens are not to be copied into examples. All MCP clients can be cut off at once from Agent connections -> Disconnect all on the dashboard. Scopes are not published.\n  sources:\n  - https://usepakt.ai/docs/reference\n  - https://usepakt.ai/docs/guides/quickstart\n"
source_yaml_url: https://artifacts.apis.io/usepakt-ai/authentication/usepakt-ai-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- AI Agents
- Agentic Finance
- Transaction Signing
- Spending Limits
- Cryptocurrency
- Trading
- Payments
- MCP
---
