---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bevsignal-io-coverage-api-openapi.yml
  format: yaml
  label: BevSignal Coverage API
  slug: bevsignal-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-coverage-api-openapi.yml
- filename: bevsignal-io-history-api-openapi.yml
  format: yaml
  label: BevSignal History API
  slug: bevsignal-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-history-api-openapi.yml
- filename: bevsignal-io-inventory-api-openapi.yml
  format: yaml
  label: BevSignal Inventory API
  slug: bevsignal-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-inventory-api-openapi.yml
- filename: bevsignal-io-products-api-openapi.yml
  format: yaml
  label: BevSignal Products API
  slug: bevsignal-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-products-api-openapi.yml
- filename: bevsignal-io-stores-api-openapi.yml
  format: yaml
  label: BevSignal Stores API
  slug: bevsignal-io-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-stores-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BevSignal Authentication
name_suffix: Authentication
oauth_flows: []
overview: BevSignal secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: BevSignal
provider_slug: bevsignal-io
scheme_count: 2
schemes:
- description: BevSignal API key (bsk_...) or OAuth 2.1 access token (bsa_...).
  env_var: BEVSIGNAL_KEY
  header: 'Authorization: Bearer bsk_...'
  key_prefixes:
    api_key: bsk_
    oauth_access_token: bsa_
  name: BearerAuth
  obtain: Create a free key at https://bevsignal.io/signup; copy it from the dashboard. Keys can be revoked from the dashboard.
  scheme: bearer
  sources:
  - openapi/bevsignal-io-openapi.yml
  - https://bevsignal.io/llms-full.txt
  type: http
- authorization_endpoint: https://bevsignal.io/oauth/authorize
  authorization_server_metadata: https://bevsignal.io/.well-known/oauth-authorization-server
  code_challenge_methods:
  - S256
  description: 'Claude, ChatGPT and browser-based MCP clients sign in through the browser; the MCP endpoint advertises its protected-resource metadata in WWW-Authenticate. Authorization code + PKCE (S256), public clients (token_endpoint_auth_methods_supported: none), dynamic client registration.'
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://bevsignal.io
  name: OAuth 2.1 (MCP clients)
  note: Endpoints read from the published metadata documents only; none of them was called.
  protected_resource_metadata: https://bevsignal.io/.well-known/oauth-protected-resource
  registration_endpoint: https://bevsignal.io/oauth/register
  scopes: none advertised in the authorization server metadata
  sources:
  - https://bevsignal.io/.well-known/oauth-authorization-server
  - https://bevsignal.io/llms-full.txt
  token_endpoint: https://bevsignal.io/oauth/token
  type: oauth2
slug: bevsignal-io-authentication
source_filename: bevsignal-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://bevsignal.io/docs\n- https://bevsignal.io/llms-full.txt\n- https://bevsignal.io/.well-known/oauth-authorization-server\n- openapi/bevsignal-io-openapi.yml\ndocs: https://bevsignal.io/docs\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: BevSignal API key (bsk_...) or OAuth 2.1 access token (bsa_...).\n  key_prefixes:\n    api_key: bsk_\n    oauth_access_token: bsa_\n  header: 'Authorization: Bearer bsk_...'\n  obtain: Create a free key at https://bevsignal.io/signup; copy it from the dashboard. Keys can be revoked from\n    the dashboard.\n  env_var: BEVSIGNAL_KEY\n  sources:\n  - openapi/bevsignal-io-openapi.yml\n  - https://bevsignal.io/llms-full.txt\n- name: OAuth 2.1 (MCP clients)\n  type: oauth2\n  description: 'Claude, ChatGPT and browser-based MCP clients sign in through the browser; the MCP endpoint advertises\n    its protected-resource\
  \ metadata in WWW-Authenticate. Authorization code + PKCE (S256), public clients (token_endpoint_auth_methods_supported:\n    none), dynamic client registration.'\n  protected_resource_metadata: https://bevsignal.io/.well-known/oauth-protected-resource\n  authorization_server_metadata: https://bevsignal.io/.well-known/oauth-authorization-server\n  issuer: https://bevsignal.io\n  authorization_endpoint: https://bevsignal.io/oauth/authorize\n  token_endpoint: https://bevsignal.io/oauth/token\n  registration_endpoint: https://bevsignal.io/oauth/register\n  grant_types:\n  - authorization_code\n  - refresh_token\n  code_challenge_methods:\n  - S256\n  scopes: none advertised in the authorization server metadata\n  note: Endpoints read from the published metadata documents only; none of them was called.\n  sources:\n  - https://bevsignal.io/.well-known/oauth-authorization-server\n  - https://bevsignal.io/llms-full.txt\n"
source_yaml_url: https://artifacts.apis.io/bevsignal-io/authentication/bevsignal-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Alcohol
- Beverages
- Retail
- Pricing Data
- Market Data
- MCP
- Canada
- Inventory
---
