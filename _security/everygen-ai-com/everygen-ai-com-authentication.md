---
anonymous_access: false
api_key_in: []
api_specs:
- filename: everygen-ai-com-openapi-generated.yml
  format: yaml
  label: EveryGen Automation API
  slug: everygen-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/everygen-ai-com/openapi/_ae-authored/everygen-ai-com-openapi-generated.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EveryGen AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: EveryGen AI secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: EveryGen AI
provider_slug: everygen-ai-com
scheme_count: 1
schemes:
- applies_to:
  - EveryGen Automation API
  - EveryGen MCP Server
  authorizationUrl: https://everygen-ai.com/api/plugin-auth/oauth2/authorize
  bearer_methods:
  - header
  discovery: https://everygen-ai.com/api/plugin-auth/.well-known/oauth-authorization-server
  dynamic_client_registration: true
  flow: authorizationCode
  issuer: https://everygen-ai.com/api/plugin-auth
  name: oauth2
  pkce: S256
  refresh_rotation: true
  registrationUrl: https://everygen-ai.com/api/plugin-auth/oauth2/register
  resources:
  - https://everygen-ai.com/mcp
  - https://everygen-ai.com/api/mcp
  tokenUrl: https://everygen-ai.com/api/plugin-auth/oauth2/token
  token_lifetime:
    access_token: last up to five minutes
    refresh_token: up to thirty days
    source: https://everygen-ai.com/privacy-policy
  type: oauth2
slug: everygen-ai-com-authentication
source_filename: everygen-ai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://raw.githubusercontent.com/bytevirts/everygen-integrations/main/API.md\n- https://everygen-ai.com/mcp\ndocs: https://github.com/bytevirts/everygen-integrations/blob/main/API.md\nsummary:\n  types:\n  - oauth2\n  api_key: false\n  note: OAuth 2.1 style authorization code with S256 PKCE for both the Automation API and the MCP server. No API\n    keys; website session cookies are not API credentials.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://everygen-ai.com/api/plugin-auth\n  discovery: https://everygen-ai.com/api/plugin-auth/.well-known/oauth-authorization-server\n  authorizationUrl: https://everygen-ai.com/api/plugin-auth/oauth2/authorize\n  tokenUrl: https://everygen-ai.com/api/plugin-auth/oauth2/token\n  registrationUrl: https://everygen-ai.com/api/plugin-auth/oauth2/register\n  dynamic_client_registration: true\n  bearer_methods:\n  - header\n  resources:\n\
  \  - https://everygen-ai.com/mcp\n  - https://everygen-ai.com/api/mcp\n  token_lifetime:\n    access_token: last up to five minutes\n    refresh_token: up to thirty days\n    source: https://everygen-ai.com/privacy-policy\n  refresh_rotation: true\n  applies_to:\n  - EveryGen Automation API\n  - EveryGen MCP Server\n"
source_yaml_url: https://artifacts.apis.io/everygen-ai-com/authentication/everygen-ai-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Artificial Intelligence
- Video Generation
- Image Generation
- Audio Generation
- Creative Studio
- Machine Learning
---
