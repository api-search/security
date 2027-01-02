---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: IQFluence Authentication
name_suffix: Authentication
oauth_flows: []
overview: IQFluence declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: IQFluence
provider_slug: iqfluence-io
scheme_count: 3
schemes:
- authorization_endpoint: https://mcp.iqfluence.io/authorize
  evidence: https://mcp.iqfluence.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_endpoint: https://mcp.iqfluence.io/register
  revocation_endpoint: https://mcp.iqfluence.io/revoke
  surface: MCP
  token_endpoint: https://mcp.iqfluence.io/token
  type: oauth2
- evidence: https://iqfluence.io/docs/mcp
  header: Authorization
  in: header
  name: bearerApiKey
  note: 'For scripts and CI, create a key in Profile → API keys and send Authorization: Bearer <your API key>.'
  scheme: bearer
  surface: MCP
  type: http
- evidence: https://iqfluence.io/public/influencer-marketing-api
  name: apiKey
  note: API page says discovery, enrichment, overlap, contacts and campaign reporting "all run from one key"; header name and format are in the authenticated API documentation only.
  surface: REST API
  type: apiKey
slug: iqfluence-io-authentication
source_filename: iqfluence-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://iqfluence.io/docs/mcp\n- https://iqfluence.io/ai-info/influencer-marketing-api/index.md\n- https://mcp.iqfluence.io/.well-known/oauth-authorization-server\ndocs: https://iqfluence.io/docs/mcp\nsummary: 'The MCP server uses OAuth 2.1 (authorization code + PKCE S256, dynamic client registration advertised) or an account API key sent as Authorization: Bearer. The REST Influencer Marketing API authenticates\n  with an account key (\"one key\"); its reference documentation is behind sign-in.'\nschemes:\n- name: oauth2\n  type: oauth2\n  surface: MCP\n  flows:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://mcp.iqfluence.io/authorize\n  token_endpoint: https://mcp.iqfluence.io/token\n  registration_endpoint: https://mcp.iqfluence.io/register\n  revocation_endpoint: https://mcp.iqfluence.io/revoke\n  evidence: https://mcp.iqfluence.io/.well-known/oauth-authorization-server\n-\
  \ name: bearerApiKey\n  type: http\n  scheme: bearer\n  surface: MCP\n  in: header\n  header: Authorization\n  note: 'For scripts and CI, create a key in Profile → API keys and send Authorization: Bearer <your API key>.'\n  evidence: https://iqfluence.io/docs/mcp\n- name: apiKey\n  type: apiKey\n  surface: REST API\n  note: API page says discovery, enrichment, overlap, contacts and campaign reporting \"all run from one key\"; header name and format are in the authenticated API documentation only.\n  evidence: https://iqfluence.io/public/influencer-marketing-api\n"
source_yaml_url: https://artifacts.apis.io/iqfluence-io/authentication/iqfluence-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Influencer Marketing
- Creator Data
- Social Media
- Marketing
- MCP
- Instagram
- TikTok
- YouTube
---
