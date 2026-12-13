---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tonnode-io-openapi-generated.yml
  format: yaml
  label: TONNode API
  slug: tonnode-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tonnode-io/openapi/_ae-authored/tonnode-io-openapi-generated.yml
auth_types: []
description: Authentication for TONNode MCP API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TONNode Authentication
name_suffix: Authentication
oauth_flows: []
overview: TONNode declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TONNode
provider_slug: tonnode-io
scheme_count: 1
schemes:
- evidence: MCP → an API key ( tn_live_… ). Send it as a bearer token to the hosted endpoint.
  header: Authorization
  how_to_obtain: Sign in at tonnode.io/dashboard with a TON wallet or Telegram, then copy the key that looks like tn_live_…
  location: header
  name: Authorization
  type: http-bearer
slug: tonnode-io-authentication
source_filename: tonnode-io-authentication.yml
source_heading: Authentication Profile
source_url: https://tonnode.io/en/blog/agent-swap-ton-noncustodial
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tonnode.io/en/blog/agent-swap-ton-noncustodial\nsources:\n- https://tonnode.io/en/blog/agent-swap-ton-noncustodial\n- https://tonnode.io/en/docs\n- https://tonnode.io/en/docs/mcp\n- https://tonnode.io/en/blog/connect-claude-cursor-to-ton\ndescription: Authentication for TONNode MCP API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: MCP → an API key ( tn_live_… ). Send it as a bearer token to the hosted endpoint.\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in at tonnode.io/dashboard with a TON wallet or Telegram, then copy the key that looks like tn_live_…\nnote: 'Other header spellings such as a bare \"Authorization: <key>\" and \"X-API-Key: <key>\" are also accepted, but the primary documented scheme\n  is the Bearer token in the Authorization header.'\ndocs: https://tonnode.io/en/blog/agent-swap-ton-noncustodial\n"
source_yaml_url: https://artifacts.apis.io/tonnode-io/authentication/tonnode-io-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- Analytics
- Cross-Chain
---
