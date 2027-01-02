---
anonymous_access: true
api_key_in: []
api_specs:
- filename: peptidal-ai-health-json-api-openapi.yml
  format: yaml
  label: Peptidal Health.json API
  slug: peptidal-ai-health-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-health-json-api-openapi.yml
- filename: peptidal-ai-mcp-api-openapi.yml
  format: yaml
  label: Peptidal MCP API
  slug: peptidal-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-mcp-api-openapi.yml
- filename: peptidal-ai-well-known-api-openapi.yml
  format: yaml
  label: Peptidal .well Known API
  slug: peptidal-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/peptidal-ai/openapi/peptidal-ai-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Peptidal Authentication
name_suffix: Authentication
oauth_flows: []
overview: Peptidal declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Peptidal
provider_slug: peptidal-ai
scheme_count: 3
schemes:
- applies_to: read tools, pages, llms.txt, /.well-known/*
  name: anonymous-reads
  type: none
- applies_to:
  - a2a_handoff
  - create_order_intent
  - find_licensed_supplier
  - get_availability
  - get_lot_coa
  - get_price
  bearer_methods:
  - header
  client_auth:
  - client_secret_basic
  - client_secret_post
  flow: clientCredentials
  jwks: https://peptides-registry.ai/oauth/jwks.json
  metadata: https://peptides-registry.ai/.well-known/oauth-authorization-server
  name: peptides-registry-oauth
  protected_resource_metadata: https://peptidal.ai/.well-known/oauth-protected-resource
  registration: https://peptides-registry.ai/oauth/register
  revocation: https://peptides-registry.ai/oauth/revoke
  scopes:
  - peptides.read
  - peptides.transact
  tokenUrl: https://peptides-registry.ai/oauth/token
  token_format: JWT ES256, kid a2ap-as-2026-09, 1 hour
  type: oauth2
- applies_to: registry-truth resolves and order-intent settlement
  description: x402 v2, USDC and Open USD on Base; a 402 on /api is the x402 offer
  name: x402
  type: payment
slug: peptidal-ai-authentication
source_filename: peptidal-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://peptidal.ai/auth.md\ndocs: https://peptidal.ai/auth.md\nsummary: Reads on the MCP door and every page/well-known document are open with no authentication. Transacting tools require an OAuth 2.0 client-credentials Bearer JWT (ES256, 1 hour) from the issuer peptides-registry.ai after dynamic client registration. Registry-truth resolves and order intents settle by x402 payment, not a token.\nschemes:\n- name: anonymous-reads\n  type: none\n  applies_to: read tools, pages, llms.txt, /.well-known/*\n- name: peptides-registry-oauth\n  type: oauth2\n  flow: clientCredentials\n  registration: https://peptides-registry.ai/oauth/register\n  tokenUrl: https://peptides-registry.ai/oauth/token\n  revocation: https://peptides-registry.ai/oauth/revoke\n  metadata: https://peptides-registry.ai/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://peptidal.ai/.well-known/oauth-protected-resource\n  token_format:\
  \ JWT ES256, kid a2ap-as-2026-09, 1 hour\n  jwks: https://peptides-registry.ai/oauth/jwks.json\n  bearer_methods:\n  - header\n  scopes:\n  - peptides.read\n  - peptides.transact\n  client_auth:\n  - client_secret_basic\n  - client_secret_post\n  applies_to:\n  - a2a_handoff\n  - create_order_intent\n  - find_licensed_supplier\n  - get_availability\n  - get_lot_coa\n  - get_price\n- name: x402\n  type: payment\n  description: x402 v2, USDC and Open USD on Base; a 402 on /api is the x402 offer\n  applies_to: registry-truth resolves and order-intent settlement\n"
source_yaml_url: https://artifacts.apis.io/peptidal-ai/authentication/peptidal-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Peptides
- Pharmaceuticals
- Regulatory Compliance
- MCP
- A2A
- Agentic Commerce
- x402
---
