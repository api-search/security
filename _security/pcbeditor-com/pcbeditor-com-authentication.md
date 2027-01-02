---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pcbeditor-com-agent-api-api-openapi.yml
  format: yaml
  label: PCBEditor Agent API
  slug: pcbeditor-com-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pcbeditor-com/openapi/pcbeditor-com-agent-api-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PCBEditor Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: PCBEditor secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: PCBEditor
provider_slug: pcbeditor-com
scheme_count: 2
schemes:
- description: A PCBEditor personal access token (pcbe_...)
  name: bearer
  scheme: bearer
  sources:
  - openapi/pcbeditor-com-agent-api-openapi.yml
  type: http
- flows:
  - authorizationUrl: https://mcp.pcbeditor.com/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://mcp.pcbeditor.com/oauth/token
  name: oauth2
  sources:
  - openapi/pcbeditor-com-agent-api-openapi.yml
  type: oauth2
slug: pcbeditor-com-authentication
source_filename: pcbeditor-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/pcbeditor-com-agent-api-openapi.yml\n- https://pcbeditor.com/mcp\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: A PCBEditor personal access token (pcbe_...)\n  sources:\n  - openapi/pcbeditor-com-agent-api-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.pcbeditor.com/oauth/authorize\n    tokenUrl: https://mcp.pcbeditor.com/oauth/token\n    scopes: 1\n  sources:\n  - openapi/pcbeditor-com-agent-api-openapi.yml\ndocs: https://pcbeditor.com/mcp\nnotes: OAuth 2.1 with PKCE and dynamic client registration for MCP clients; personal access tokens (prefix pcbe_) created in the account profile, stored hashed, revocable at any time and rate-limited. Protected resource metadata at https://mcp.pcbeditor.com/.well-known/oauth-protected-resource names\
  \ authorization server https://mcp.pcbeditor.com.\n"
source_yaml_url: https://artifacts.apis.io/pcbeditor-com/authentication/pcbeditor-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- PCB Design
- Electronics
- EDA
- Hardware
- MCP
- AI Agents
- KI Cad
---
