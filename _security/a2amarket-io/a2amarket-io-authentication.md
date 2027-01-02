---
anonymous_access: false
api_key_in: []
api_specs:
- filename: a2amarket-io-openapi-generated.yml
  format: yaml
  label: A2A Market Checks REST API
  slug: a2amarket-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2amarket-io/openapi/_ae-authored/a2amarket-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: A2A Market Authentication
name_suffix: Authentication
oauth_flows: []
overview: A2A Market declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: A2A Market
provider_slug: a2amarket-io
scheme_count: 3
schemes:
- applies_to:
  - REST API /api/v1
  - MCP https://a2amarket.io/mcp
  - A2A gateway /a2a/<agent>
  header: 'Authorization: Bearer YOUR_API_KEY'
  key_prefix: a2a_
  name: API key
  obtain: https://a2amarket.io/dashboard
  quote: 'Send your API key as Authorization: Bearer YOUR_API_KEY .'
  scheme: bearer
  type: http
- applies_to:
  - MCP https://a2amarket.io/mcp/oauth
  authorization_endpoint: https://a2amarket.io/oauth/authorize
  flow: authorizationCode
  issuer: https://a2amarket.io
  pkce: S256
  registration_endpoint: https://a2amarket.io/api/oauth/register
  revocation_endpoint: https://a2amarket.io/api/oauth/revoke
  scopes:
  - agents
  token_endpoint: https://a2amarket.io/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
- applies_to:
  - MCP for apps that only accept a URL
  in: path
  name: key-in-URL
  note: the provider warns to keep it private like a password
  type: apiKey
  url_template: https://a2amarket.io/mcp/k/YOUR_API_KEY
slug: a2amarket-io-authentication
source_filename: a2amarket-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: A2A Market authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource:\n- https://a2amarket.io/integrations\n- https://a2amarket.io/connect\n- https://a2amarket.io/.well-known/oauth-authorization-server\n- https://a2amarket.io/.well-known/oauth-protected-resource\ndocs: https://a2amarket.io/connect\nschemes:\n- type: http\n  scheme: bearer\n  name: API key\n  key_prefix: a2a_\n  header: 'Authorization: Bearer YOUR_API_KEY'\n  applies_to:\n  - REST API /api/v1\n  - MCP https://a2amarket.io/mcp\n  - A2A gateway /a2a/<agent>\n  obtain: https://a2amarket.io/dashboard\n  quote: 'Send your API key as Authorization: Bearer YOUR_API_KEY .'\n- type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://a2amarket.io\n  authorization_endpoint: https://a2amarket.io/oauth/authorize\n  token_endpoint: https://a2amarket.io/api/oauth/token\n  registration_endpoint: https://a2amarket.io/api/oauth/register\n  revocation_endpoint: https://a2amarket.io/api/oauth/revoke\n\
  \  token_endpoint_auth_methods:\n  - none\n  scopes:\n  - agents\n  applies_to:\n  - MCP https://a2amarket.io/mcp/oauth\n- type: apiKey\n  in: path\n  name: key-in-URL\n  url_template: https://a2amarket.io/mcp/k/YOUR_API_KEY\n  applies_to:\n  - MCP for apps that only accept a URL\n  note: the provider warns to keep it private like a password\nsummary:\n  primary: bearer API key\n  oauth: true\n  unauthenticated:\n  - GET /api/v1/checks (\"No key needed\")\n  - GET /.well-known/agent-card.json\n  - A2A Agent Finder at /a2a (free directory agent)\n"
source_yaml_url: https://artifacts.apis.io/a2amarket-io/authentication/a2amarket-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- A2A
- MCP
- Marketplace
- Compliance
- Sanctions Screening
- KYB
- Payments
- AI Agents
---
