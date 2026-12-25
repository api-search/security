---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: probed
name: Forthroute Authentication
name_suffix: Authentication
oauth_flows: []
overview: Forthroute declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Forthroute
provider_slug: forthroute-io
scheme_count: 3
schemes:
- authorization_endpoint: https://app.forthroute.io/oauth/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  issuer: https://app.forthroute.io
  name: oauth2
  pkce: S256
  protected_resource_metadata: https://app.forthroute.io/.well-known/oauth-protected-resource/mcp
  registration_endpoint: https://app.forthroute.io/oauth/register
  revocation_endpoint: https://app.forthroute.io/oauth/revoke
  scopes:
  - returns:read
  - returns:write
  token_endpoint: https://app.forthroute.io/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
  version: OAuth 2.1 (per app.forthroute.io/llms.txt "Connected Shopify Store Tools (OAuth 2.1)")
- description: 'The headless CLI passes a store API key as "Authorization: Bearer <key>" (README example key prefix "fr_..."). Each AI connection appears as an API key named "Assistant (AI connector)" in ForthRoute → Settings → Integrations; revoking it disconnects immediately.'
  name: bearer-api-key
  scheme: bearer
  source: https://github.com/Reits0/forth-agent-skills
  type: http
- description: calculate_return_profit_impact and evaluate_keep_it_or_exchange_rule are "Public (no sign-in)".
  name: public
  type: none
slug: forthroute-io-authentication
source_filename: forthroute-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Forthroute authentication\ngenerated: '2026-12-25'\nmethod: probed\nsource: https://app.forthroute.io/.well-known/oauth-authorization-server\ndocs: https://app.forthroute.io/docs/ai-connector\nsurface: MCP server https://app.forthroute.io/mcp (no REST/OpenAPI contract is published)\nschemes:\n- name: oauth2\n  type: oauth2\n  version: OAuth 2.1 (per app.forthroute.io/llms.txt \"Connected Shopify Store Tools (OAuth 2.1)\")\n  flows:\n  - authorization_code\n  pkce: S256\n  issuer: https://app.forthroute.io\n  authorization_endpoint: https://app.forthroute.io/oauth/authorize\n  token_endpoint: https://app.forthroute.io/oauth/token\n  registration_endpoint: https://app.forthroute.io/oauth/register\n  revocation_endpoint: https://app.forthroute.io/oauth/revoke\n  token_endpoint_auth_methods: [none]\n  client_id_metadata_document_supported: true\n  scopes: [returns:read, returns:write]\n  bearer_methods: [header]\n  protected_resource_metadata: https://app.forthroute.io/.well-known/oauth-protected-resource/mcp\n\
  - name: bearer-api-key\n  type: http\n  scheme: bearer\n  description: 'The headless CLI passes a store API key as \"Authorization: Bearer <key>\" (README example key\n    prefix \"fr_...\"). Each AI connection appears as an API key named \"Assistant (AI connector)\" in ForthRoute\n    → Settings → Integrations; revoking it disconnects immediately.'\n  source: https://github.com/Reits0/forth-agent-skills\n- name: public\n  type: none\n  description: 'calculate_return_profit_impact and evaluate_keep_it_or_exchange_rule are \"Public (no sign-in)\".'\nnote: Connection flow per docs - you are asked for your store name, then approve the connection inside Shopify\n  admin; access is read-only unless \"Also allow approving and declining returns\" is ticked. Only published\n  discovery documents were fetched (GET); no auth endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/forthroute-io/authentication/forthroute-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Returns Management
- Exchanges
- Shopify
- E-Commerce
- Shipping Labels
- MCP
---
