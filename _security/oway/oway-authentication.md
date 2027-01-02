---
anonymous_access: false
api_key_in: []
api_specs:
- filename: oway-authentication-api-openapi.yml
  format: yaml
  label: Oway Authentication API
  slug: oway-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oway/openapi/oway-authentication-api-openapi.yml
- filename: oway-carrier-api-api-openapi.yml
  format: yaml
  label: Oway Carrier API
  slug: oway-carrier-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oway/openapi/oway-carrier-api-api-openapi.yml
- filename: oway-shipper-api-api-openapi.yml
  format: yaml
  label: Oway Shipper API
  slug: oway-shipper-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/oway/openapi/oway-shipper-api-api-openapi.yml
auth_types: []
description: Authentication for Oway APIs uses a combination of OAuth2 client‑credentials flow to obtain a Bearer token and a company API key sent as a custom header.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Oway Authentication
name_suffix: Authentication
oauth_flows: []
overview: Oway declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Oway
provider_slug: oway
scheme_count: 3
schemes:
- bearer_format: JWT
  evidence: Exchange client credentials for an access token.
  flows:
  - client_credentials
  how_to_obtain: Send a POST request to the token endpoint with a JSON body containing `clientId` and `clientSecret` as shown in the TokenRequest schema.
  name: OAuth2 Client Credentials
  note: Client-credentials exchange is a JSON body (clientId/clientSecret) to POST /v1/auth/token rather than an RFC 6749 form post; the OpenAPI models it as http bearer.
  scopes:
  - shipper
  - carrier
  token_lifetime: Tokens are valid for 24 hours.
  token_url: https://api.oway.io/v1/auth/token
  type: oauth2
- evidence: 'Send the token as `Authorization: Bearer ...` and the company key as `x-oway-api-key` on subsequent calls.'
  header: x-oway-api-key
  key_prefixes:
    carrier: oway_ck_
    shipper: oway_sk_
  location: header
  name: Company API key
  obtain: Generate keys in your Oway portal (Settings → API Keys).
  type: apiKey
- authorization_url: https://api.oway.io/v1/mcp/oauth/authorize
  evidence: https://api.oway.io/.well-known/oauth-authorization-server (200, 2026-12-23)
  flows:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:token-exchange
  name: MCP OAuth authorization server
  note: Advertised by published metadata only; not described in the developer docs.
  pkce:
  - S256
  scopes:
  - oway:staff
  - oway:shipper
  - oway:mcp
  token_url: https://api.oway.io/v1/mcp/oauth/token
  type: oauth2
slug: oway-authentication
source_filename: oway-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.oway.io/docs/authentication-and-environments.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.oway.io/docs/authentication-and-environments.md\nsources:\n- https://docs.oway.io/docs/authentication-and-environments.md\n- https://docs.oway.io/docs/authentication-and-environments\n- https://docs.oway.io/reference/gettoken.md\n- https://docs.oway.io/docs/getting-started.md\ndescription: Authentication for Oway APIs uses a combination of OAuth2 client‑credentials flow to obtain a Bearer token and a company API key\n  sent as a custom header.\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: Exchange client credentials for an access token.\n  flows:\n  - client_credentials\n  token_url: https://api.oway.io/v1/auth/token\n  scopes:\n  - shipper\n  - carrier\n  how_to_obtain: Send a POST request to the token endpoint with a JSON body containing `clientId` and `clientSecret` as shown in the TokenRequest\n    schema.\n  token_lifetime: Tokens are\
  \ valid for 24 hours.\n  bearer_format: JWT\n  note: Client-credentials exchange is a JSON body (clientId/clientSecret) to POST /v1/auth/token rather than an RFC 6749 form post; the OpenAPI\n    models it as http bearer.\n- type: apiKey\n  name: Company API key\n  evidence: 'Send the token as `Authorization: Bearer ...` and the company key as `x-oway-api-key` on subsequent calls.'\n  location: header\n  header: x-oway-api-key\n  key_prefixes:\n    shipper: oway_sk_\n    carrier: oway_ck_\n  obtain: Generate keys in your Oway portal (Settings → API Keys).\n- type: oauth2\n  name: MCP OAuth authorization server\n  evidence: https://api.oway.io/.well-known/oauth-authorization-server (200, 2026-12-23)\n  flows:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:token-exchange\n  authorization_url: https://api.oway.io/v1/mcp/oauth/authorize\n  token_url: https://api.oway.io/v1/mcp/oauth/token\n  pkce:\n  - S256\n  scopes:\n  - oway:staff\n  - oway:shipper\n  -\
  \ oway:mcp\n  note: Advertised by published metadata only; not described in the developer docs.\ndocs: https://docs.oway.io/docs/authentication-and-environments.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\nrequired_together: Both the bearer token and the x-oway-api-key are required on external shipper/carrier calls.\n"
source_yaml_url: https://artifacts.apis.io/oway/authentication/oway-authentication.yml
summary_line: 3 schemes
tags:
- Industrial Automation
- Supply Chain
- Logistics
- Robotics
- Platform
- IOI
- Freight
- Shipping
- Webhook
---
