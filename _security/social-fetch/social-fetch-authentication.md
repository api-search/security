---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: social-fetch-openapi.json
  format: json
  label: Social Fetch API
  slug: social-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/social-fetch/openapi/social-fetch-openapi.json
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Social Fetch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Social Fetch secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Social Fetch
provider_slug: social-fetch
scheme_count: 2
schemes:
- description: 'API key starting sfk_. The only credential the REST API reads; Authorization: Bearer is ignored there.'
  in: header
  key_prefix: sfk_
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/social-fetch-openapi.json
  type: apiKey
- applies_to: https://api.socialfetch.dev/mcp
  authorizationUrl: https://app.socialfetch.dev/api/auth/oauth2/authorize
  description: Browser sign-in for MCP clients, with an x-api-key header as the alternative.
  flows:
  - authorizationCode
  name: McpOAuth
  pkce: true
  scopes: scopes/social-fetch-scopes.yml
  tokenUrl: https://app.socialfetch.dev/api/auth/oauth2/token
  type: oauth2
slug: social-fetch-authentication
source_filename: social-fetch-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://www.socialfetch.dev/docs/authentication\n- https://www.socialfetch.dev/docs/integrations/mcp\n- https://www.socialfetch.dev/docs/integrations/x402\n- openapi/social-fetch-openapi.json\ndocs: https://www.socialfetch.dev/docs/authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'API key starting sfk_. The only credential the REST API reads; Authorization: Bearer is ignored\n    there.'\n  key_prefix: sfk_\n  sources:\n  - openapi/social-fetch-openapi.json\n- name: McpOAuth\n  type: oauth2\n  applies_to: https://api.socialfetch.dev/mcp\n  description: Browser sign-in for MCP clients, with an x-api-key header as the alternative.\n  flows:\n  - authorizationCode\n  pkce: true\n  authorizationUrl: https://app.socialfetch.dev/api/auth/oauth2/authorize\n  tokenUrl: https://app.socialfetch.dev/api/auth/oauth2/token\n\
  \  scopes: scopes/social-fetch-scopes.yml\nkeyless:\n  mechanism: x402\n  network: Base\n  asset: USDC\n  docs: https://www.socialfetch.dev/docs/integrations/x402\n  discovery: https://api.socialfetch.dev/.well-known/x402\n  note: A paid lookup sent without a key answers 402 with a payment offer.\n"
source_yaml_url: https://artifacts.apis.io/social-fetch/authentication/social-fetch-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Social Media
- Web Scraping
- Data
- Social Listening
- Creators
- Transcripts
- Search
- Monitoring
- MCP
- x402
---
