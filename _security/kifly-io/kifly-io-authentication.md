---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kifly-io-openapi-generated.yml
  format: yaml
  label: Kifly — Agentic Commerce & Payments API
  slug: kifly-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kifly-io/openapi/_ae-authored/kifly-io-openapi-generated.yml
auth_types: []
description: Authentication methods for Kifly APIs
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Kifly — Agentic Commerce & Payments Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kifly — Agentic Commerce & Payments declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Kifly — Agentic Commerce & Payments
provider_slug: kifly-io
scheme_count: 4
schemes:
- evidence: 'Authorization: Bearer kfa_live_xxxxxxxxxxxxxxxx'
  header: Authorization
  how_to_obtain: Create one in the seller dashboard under Developer → API Keys.
  location: header
  name: Seller API key
  type: http-bearer
- evidence: 'Authorization: Bearer kfn_live_xxxxxxxxxxxxxxxx'
  header: Authorization
  how_to_obtain: An agent credential for paying from the agent's own wallet; request one with your email and a code, or a developer account can also create one.
  location: header
  name: Network key
  type: http-bearer
- authorize_url: https://kifly.ai/.well-known/oauth-authorization-server
  evidence: OAuth 2.1 Discovery at https://kifly.ai/.well-known/oauth-authorization-server , with dynamic client registration at https://kifly.ai/oauth/register .
  header: Authorization
  how_to_obtain: Dynamic client registration at https://kifly.ai/oauth/register with PKCE S256 required.
  location: header
  name: OAuth 2.1
  scopes:
  - buyer:write
  token_url: https://kifly.ai/.well-known/oauth-authorization-server
  type: oauth2
- evidence: 'UCP-Agent: profile="https://<your-platform-domain>/agents/nova"'
  header: UCP-Agent
  how_to_obtain: Send your agent's UCP profile URL in the UCP-Agent header.
  location: header
  name: UCP-Agent header
  type: other
slug: kifly-io-authentication
source_filename: kifly-io-authentication.yml
source_heading: Authentication Profile
source_url: https://kifly.ai/docs/mcp
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://kifly.ai/docs/mcp\nsources:\n- https://kifly.ai/docs/mcp\n- https://kifly.ai/docs/rest\n- https://kifly.ai/docs/autonomous-agent-quickstart\n- https://kifly.ai/docs/seller-onboarding\ndescription: Authentication methods for Kifly APIs\nschemes:\n- type: http-bearer\n  name: Seller API key\n  evidence: 'Authorization: Bearer kfa_live_xxxxxxxxxxxxxxxx'\n  location: header\n  header: Authorization\n  how_to_obtain: Create one in the seller dashboard under Developer → API Keys.\n- type: http-bearer\n  name: Network key\n  evidence: 'Authorization: Bearer kfn_live_xxxxxxxxxxxxxxxx'\n  location: header\n  header: Authorization\n  how_to_obtain: An agent credential for paying from the agent's own wallet; request one with your email and a code, or a developer account can\n    also create one.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: OAuth 2.1 Discovery at https://kifly.ai/.well-known/oauth-authorization-server\
  \ , with dynamic client registration at https://kifly.ai/oauth/register\n    .\n  location: header\n  header: Authorization\n  token_url: https://kifly.ai/.well-known/oauth-authorization-server\n  authorize_url: https://kifly.ai/.well-known/oauth-authorization-server\n  scopes:\n  - buyer:write\n  how_to_obtain: Dynamic client registration at https://kifly.ai/oauth/register with PKCE S256 required.\n- type: other\n  name: UCP-Agent header\n  evidence: 'UCP-Agent: profile=\"https://<your-platform-domain>/agents/nova\"'\n  location: header\n  header: UCP-Agent\n  how_to_obtain: Send your agent's UCP profile URL in the UCP-Agent header.\ndocs: https://kifly.ai/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/kifly-io/authentication/kifly-io-authentication.yml
summary_line: 4 schemes
tags:
- Payments
- AI Checkout
- E‑commerce Integration
- Merchant Tools
---
