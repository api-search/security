---
anonymous_access: false
api_key_in: []
api_specs:
- filename: munchstudio-com-a2a-api-openapi.yml
  format: yaml
  label: Munch Studio A2A API
  slug: munchstudio-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-a2a-api-openapi.yml
- filename: munchstudio-com-agent-files-api-openapi.yml
  format: yaml
  label: Munch Studio Agent files API
  slug: munchstudio-com-agent-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-agent-files-api-openapi.yml
- filename: munchstudio-com-mcp-api-openapi.yml
  format: yaml
  label: Munch Studio MCP API
  slug: munchstudio-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-mcp-api-openapi.yml
- filename: munchstudio-com-search-api-openapi.yml
  format: yaml
  label: Munch Studio Search API
  slug: munchstudio-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/munchstudio-com/openapi/munchstudio-com-search-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Munch Studio Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Munch Studio secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Munch Studio
provider_slug: munchstudio-com
scheme_count: 1
schemes:
- description: OAuth 2.1 authorization code flow with PKCE (S256). Dynamic client registration at https://connect-mcp.munchstudio.com/oauth2/register; client ID metadata documents are also supported. Device authorization (RFC 8628) is available for agents without a browser. There are no API keys. See https://www.munchstudio.com/auth.md.
  flows:
  - authorizationUrl: https://connect-mcp.munchstudio.com/oauth2/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://connect-mcp.munchstudio.com/oauth2/token
  name: munchOAuth
  sources:
  - openapi/munchstudio-com-openapi.yml
  type: oauth2
slug: munchstudio-com-authentication
source_filename: munchstudio-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/munchstudio-com-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: munchOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://connect-mcp.munchstudio.com/oauth2/authorize\n    tokenUrl: https://connect-mcp.munchstudio.com/oauth2/token\n    scopes: 4\n  description: OAuth 2.1 authorization code flow with PKCE (S256). Dynamic client registration\n    at https://connect-mcp.munchstudio.com/oauth2/register; client ID metadata documents are\n    also supported. Device authorization (RFC 8628) is available for agents without a browser.\n    There are no API keys. See https://www.munchstudio.com/auth.md.\n  sources:\n  - openapi/munchstudio-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/munchstudio-com/authentication/munchstudio-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Agency Tools
- Content Creation
- Social Media
- Social Media Management
- Artificial Intelligence
- Marketing
- Video
- MCP
- A2A
---
