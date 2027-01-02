---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kugu-ai-billing-api-openapi.yml
  format: yaml
  label: Kugu Billing API
  slug: kugu-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-billing-api-openapi.yml
- filename: kugu-ai-generations-api-openapi.yml
  format: yaml
  label: Kugu Generations API
  slug: kugu-ai-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-generations-api-openapi.yml
- filename: kugu-ai-health-api-openapi.yml
  format: yaml
  label: Kugu Health API
  slug: kugu-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-health-api-openapi.yml
- filename: kugu-ai-keys-api-openapi.yml
  format: yaml
  label: Kugu Keys API
  slug: kugu-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-keys-api-openapi.yml
- filename: kugu-ai-usage-api-openapi.yml
  format: yaml
  label: Kugu Usage API
  slug: kugu-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-usage-api-openapi.yml
- filename: kugu-ai-well-known-api-openapi.yml
  format: yaml
  label: Kugu .well Known API
  slug: kugu-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugu-ai/openapi/kugu-ai-well-known-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Kugu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kugu secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Kugu
provider_slug: kugu-ai
scheme_count: 2
schemes:
- description: 'API key sent as Authorization: Bearer $KUGU_API_KEY. Keys are scoped to their own jobs; new keys show their token and webhook secret once. Keep your key on the server.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/kugu-ai-openapi.yml
  type: http
- authorization_endpoint: https://kugu.ai/oauth/authorize
  flows:
  - authorization_code
  name: kugu-oauth
  note: 'Dynamic client registration advertised; token_endpoint_auth_methods_supported: none.'
  pkce: S256
  registration_endpoint: https://kugu.ai/oauth/register
  scopes:
  - live
  sources:
  - https://kugu.ai/.well-known/oauth-authorization-server
  - https://kugu.ai/developers/mcp/
  token_endpoint: https://kugu.ai/oauth/token
  type: oauth2
  used_by:
  - remote MCP server https://kugu.ai/mcp
  - kugu login (CLI)
slug: kugu-ai-authentication
source_filename: kugu-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/kugu-ai-openapi.yml\n- https://kugu.ai/developers/api/\n- https://kugu.ai/developers/security/\n- https://kugu.ai/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/kugu-ai-openapi.yml\n  description: 'API key sent as Authorization: Bearer $KUGU_API_KEY. Keys are scoped to their own jobs; new keys show their token and webhook secret once. Keep your key on the server.'\n- name: kugu-oauth\n  type: oauth2\n  flows:\n  - authorization_code\n  pkce: S256\n  authorization_endpoint: https://kugu.ai/oauth/authorize\n  token_endpoint: https://kugu.ai/oauth/token\n  registration_endpoint: https://kugu.ai/oauth/register\n  scopes:\n  - live\n  used_by:\n  - remote MCP server https://kugu.ai/mcp\n  - kugu login (CLI)\n  sources:\n  - https://kugu.ai/.well-known/oauth-authorization-server\n  - https://kugu.ai/developers/mcp/\n\
  \  note: 'Dynamic client registration advertised; token_endpoint_auth_methods_supported: none.'\nname: Kugu authentication\ndocs: https://kugu.ai/developers/api/\n"
source_yaml_url: https://artifacts.apis.io/kugu-ai/authentication/kugu-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- App Store
- Screenshots
- App Store Optimization
- Mobile App
- Image Generation
- Design
- MCP
- Artificial Intelligence
---
