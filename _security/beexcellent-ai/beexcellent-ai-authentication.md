---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Excellent Authentication
name_suffix: Authentication
oauth_flows: []
overview: Excellent declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Excellent
provider_slug: beexcellent-ai
scheme_count: 3
schemes:
- applies_to: https://beexcellent.ai/api/mcp
  authorization_endpoint: https://beexcellent.ai/oauth/authorize
  client_id_metadata_document_supported: true
  flow: authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://beexcellent.ai
  pkce: S256
  registration_endpoint: https://beexcellent.ai/api/oauth/register
  scopes:
  - read
  - draft
  - operate
  token_endpoint: https://beexcellent.ai/api/oauth/token
  token_lifetime: A connection's access lasts an hour at a time and renews itself; each renewal works once
  type: oauth2
- applies_to: https://beexcellent.ai/api/mcp
  description: For a client that only accepts a bearer token, you can mint a scoped, expiring token for yourself under Settings -> AI assistant access in Excellent.
  scheme: bearer
  type: http
- applies_to: https://beexcellent.ai/api/mcp/public
  description: Free reference server; add it as a custom connector with no sign-in.
  type: none
slug: beexcellent-ai-authentication
source_filename: beexcellent-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://beexcellent.ai/.well-known/oauth-authorization-server\n- https://beexcellent.ai/.well-known/oauth-protected-resource/api/mcp\n- https://beexcellent.ai/mcp\ndocs: https://beexcellent.ai/mcp\nsummary: 'The signed-in MCP connector uses OAuth 2.1 authorization code with PKCE (S256), public clients (token_endpoint_auth_methods_supported:\n  none), dynamic client registration and client ID metadata documents. Access lasts an hour and renews via single-use\n  refresh. Clients that only accept a bearer token can use a scoped, expiring token minted in Settings -> AI assistant\n  access. The free reference server needs no authentication.'\nschemes:\n- type: oauth2\n  flow: authorization_code\n  pkce: S256\n  issuer: https://beexcellent.ai\n  authorization_endpoint: https://beexcellent.ai/oauth/authorize\n  token_endpoint: https://beexcellent.ai/api/oauth/token\n  registration_endpoint: https://beexcellent.ai/api/oauth/register\n\
  \  grant_types:\n  - authorization_code\n  - refresh_token\n  scopes:\n  - read\n  - draft\n  - operate\n  client_id_metadata_document_supported: true\n  token_lifetime: A connection's access lasts an hour at a time and renews itself; each renewal works once\n  applies_to: https://beexcellent.ai/api/mcp\n- type: http\n  scheme: bearer\n  description: For a client that only accepts a bearer token, you can mint a scoped, expiring token for yourself\n    under Settings -> AI assistant access in Excellent.\n  applies_to: https://beexcellent.ai/api/mcp\n- type: none\n  applies_to: https://beexcellent.ai/api/mcp/public\n  description: Free reference server; add it as a custom connector with no sign-in.\n"
source_yaml_url: https://artifacts.apis.io/beexcellent-ai/authentication/beexcellent-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Restaurant
- Hospitality
- Event
- Private Dining
- Staff Training
- MCP
- Artificial Intelligence
- Software-as-a-Service
---
