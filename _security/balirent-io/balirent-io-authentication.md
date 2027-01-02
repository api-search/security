---
anonymous_access: false
api_key_in: []
api_specs:
- filename: balirent-io-areas-api-openapi.yml
  format: yaml
  label: BaliRent Areas API
  slug: balirent-io-areas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-areas-api-openapi.yml
- filename: balirent-io-models-api-openapi.yml
  format: yaml
  label: BaliRent Models API
  slug: balirent-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-models-api-openapi.yml
- filename: balirent-io-offers-api-openapi.yml
  format: yaml
  label: BaliRent Offers API
  slug: balirent-io-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-offers-api-openapi.yml
- filename: balirent-io-variants-api-openapi.yml
  format: yaml
  label: BaliRent Variants API
  slug: balirent-io-variants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/balirent-io/openapi/balirent-io-variants-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: BaliRent Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: BaliRent secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: BaliRent
provider_slug: balirent-io
scheme_count: 1
schemes:
- applies_to: MCP server https://balirent.io/mcp
  client_id_metadata_document_supported: true
  description: 'Sign-in for AI assistants on the MCP server https://balirent.io/mcp: authorization code with PKCE (S256), public clients, dynamic registration or client ID metadata documents. Metadata: https://balirent.io/.well-known/oauth-authorization-server. The read-only endpoints below need no token.'
  dynamic_client_registration: https://balirent.io/oauth/register
  flows:
  - authorizationUrl: https://balirent.io/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://balirent.io/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  metadata: https://balirent.io/.well-known/oauth-authorization-server
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://balirent.io/.well-known/oauth-protected-resource/mcp
  revocation_endpoint: https://balirent.io/oauth/revoke
  sources:
  - openapi/balirent-io-openapi.yml
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: balirent-io-authentication
source_filename: balirent-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://balirent.io/en/mcp\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://balirent.io/oauth/authorize\n    tokenUrl: https://balirent.io/oauth/token\n    scopes: 3\n  description: 'Sign-in for AI assistants on the MCP server https://balirent.io/mcp: authorization code with PKCE (S256), public clients, dynamic registration or client ID metadata documents. Metadata: https://balirent.io/.well-known/oauth-authorization-server. The read-only endpoints below need no token.'\n  sources:\n  - openapi/balirent-io-openapi.yml\n  pkce: S256\n  dynamic_client_registration: https://balirent.io/oauth/register\n  client_id_metadata_document_supported: true\n  token_endpoint_auth_methods:\n  - none\n  revocation_endpoint: https://balirent.io/oauth/revoke\n  grant_types:\n  - authorization_code\n  - refresh_token\n\
  \  applies_to: MCP server https://balirent.io/mcp\n  metadata: https://balirent.io/.well-known/oauth-authorization-server\n  protected_resource_metadata: https://balirent.io/.well-known/oauth-protected-resource/mcp\ndocs: https://balirent.io/en/docs\nanonymous_access:\n  applies_to: BaliRent API (https://balirent.io/api/v1)\n  evidence: https://balirent.io/en/docs\n  note: 'Docs: \"Read-only, no key, no sign-up.\" and \"The API is public and needs no authentication\".'\n"
source_yaml_url: https://artifacts.apis.io/balirent-io/authentication/balirent-io-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Travel
- Vehicle Rental
- Scooter Rental
- Car Rental
- Marketplace
- Bali
- Indonesia
- MCP
- Agents
---
