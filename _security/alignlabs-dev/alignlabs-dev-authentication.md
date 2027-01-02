---
anonymous_access: true
api_key_in:
- header
api_specs:
- filename: alignlabs-dev-accounts-api-api-openapi.yml
  format: yaml
  label: Align Accounts API
  slug: alignlabs-dev-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-accounts-api-api-openapi.yml
- filename: alignlabs-dev-cross-chain-transfers-api-api-openapi.yml
  format: yaml
  label: Align Cross Chain Transfers API
  slug: alignlabs-dev-cross-chain-transfers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-cross-chain-transfers-api-api-openapi.yml
- filename: alignlabs-dev-customers-api-api-openapi.yml
  format: yaml
  label: Align Customers API
  slug: alignlabs-dev-customers-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-customers-api-api-openapi.yml
- filename: alignlabs-dev-developer-api-api-openapi.yml
  format: yaml
  label: Align Developer API
  slug: alignlabs-dev-developer-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-developer-api-api-openapi.yml
- filename: alignlabs-dev-eligibility-api-openapi.yml
  format: yaml
  label: Align Eligibility API
  slug: alignlabs-dev-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-eligibility-api-openapi.yml
- filename: alignlabs-dev-external-accounts-api-api-openapi.yml
  format: yaml
  label: Align External Accounts API
  slug: alignlabs-dev-external-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-external-accounts-api-api-openapi.yml
- filename: alignlabs-dev-files-api-api-openapi.yml
  format: yaml
  label: Align Files API
  slug: alignlabs-dev-files-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-files-api-api-openapi.yml
- filename: alignlabs-dev-offramp-api-api-openapi.yml
  format: yaml
  label: Align Offramp API
  slug: alignlabs-dev-offramp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-offramp-api-api-openapi.yml
- filename: alignlabs-dev-onramp-api-api-openapi.yml
  format: yaml
  label: Align Onramp API
  slug: alignlabs-dev-onramp-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-onramp-api-api-openapi.yml
- filename: alignlabs-dev-stablecoin-cost-index-api-openapi.yml
  format: yaml
  label: Align Stablecoin Cost Index API
  slug: alignlabs-dev-stablecoin-cost-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-stablecoin-cost-index-api-openapi.yml
- filename: alignlabs-dev-stablecoin-fees-api-openapi.yml
  format: yaml
  label: Align Stablecoin Fees API
  slug: alignlabs-dev-stablecoin-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-stablecoin-fees-api-openapi.yml
- filename: alignlabs-dev-virtual-accounts-api-api-openapi.yml
  format: yaml
  label: Align Virtual Accounts API
  slug: alignlabs-dev-virtual-accounts-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alignlabs-dev/openapi/alignlabs-dev-virtual-accounts-api-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Align Authentication
name_suffix: Authentication
oauth_flows: []
overview: Align secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Align
provider_slug: alignlabs-dev
scheme_count: 3
schemes:
- applies_to: Align API (AlignConnect) at https://api.alignlabs.dev and https://api-sandbox.alignlabs.dev
  guidance: Store your API keys securely and only use them from a secure backend environment.
  in: header
  issuance: Email to request API access, sign the developer agreement, then receive sandbox and production API keys via secure link.
  name: ApiKeyAuth
  parameter: Api-Key
  sources:
  - openapi/alignlabs-dev-align-api-openapi.yml
  - https://docs.alignlabs.dev/guides/getting-started
  type: apiKey
- applies_to: Account MCP server https://pay.alignlabs.dev/api/mcp
  authorization_servers:
  - https://pay.alignlabs.dev
  bearer_methods:
  - header
  name: Align account OAuth (MCP)
  note: Person signs in with their Align login and picks one verified account; Align emails whenever an app is connected. For apps that cannot sign in this way a read-only personal access key can be created in Align under Settings.
  scopes:
  - account:read
  - invoices:write
  - bills:write
  sources:
  - https://pay.alignlabs.dev/.well-known/oauth-protected-resource
  - https://alignlabs.dev/mcp/account
  type: oauth2
- applies_to: Open data JSON at https://alignlabs.dev/api/* and the public MCP server https://alignlabs.dev/api/mcp
  name: None (open data)
  sources:
  - https://alignlabs.dev/llms.txt
  type: none
slug: alignlabs-dev-authentication
source_filename: alignlabs-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.alignlabs.dev/guides/getting-started ; https://alignlabs.dev/mcp/account ; https://pay.alignlabs.dev/.well-known/oauth-protected-resource ; openapi/alignlabs-dev-align-api-openapi.yml\ndocs: https://docs.alignlabs.dev/guides/getting-started\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Api-Key\n  applies_to: Align API (AlignConnect) at https://api.alignlabs.dev and https://api-sandbox.alignlabs.dev\n  issuance: Email to request API access, sign the developer agreement, then receive sandbox and production API keys via secure link.\n  guidance: Store your API keys securely and only use them from a secure backend environment.\n  sources:\n  - openapi/alignlabs-dev-align-api-openapi.yml\n  - https://docs.alignlabs.dev/guides/getting-started\n- name: Align account OAuth (MCP)\n  type: oauth2\n  applies_to: Account MCP\
  \ server https://pay.alignlabs.dev/api/mcp\n  authorization_servers:\n  - https://pay.alignlabs.dev\n  scopes:\n  - account:read\n  - invoices:write\n  - bills:write\n  bearer_methods:\n  - header\n  note: Person signs in with their Align login and picks one verified account; Align emails whenever an app is connected. For apps that cannot sign in this way a read-only personal access key can be created\n    in Align under Settings.\n  sources:\n  - https://pay.alignlabs.dev/.well-known/oauth-protected-resource\n  - https://alignlabs.dev/mcp/account\n- name: None (open data)\n  type: none\n  applies_to: Open data JSON at https://alignlabs.dev/api/* and the public MCP server https://alignlabs.dev/api/mcp\n  sources:\n  - https://alignlabs.dev/llms.txt\nwebhook_signature:\n  header: x-hmac-signature\n  algorithm: HMAC-SHA256 of the payload keyed with the API auth key, hex encoded\n  docs: https://docs.alignlabs.dev/align-api/webhooks\n"
source_yaml_url: https://artifacts.apis.io/alignlabs-dev/authentication/alignlabs-dev-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Payments
- Stablecoins
- Cross-Border Payments
- Virtual Accounts
- On-Ramp
- Off-Ramp
- Fintech
- MCP
---
