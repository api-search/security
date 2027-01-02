---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nas-company-ai-discovery-api-openapi.yml
  format: yaml
  label: Nas AI discovery API
  slug: nas-company-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nas-company/openapi/nas-company-ai-discovery-api-openapi.yml
- filename: nas-company-developer-discovery-api-openapi.yml
  format: yaml
  label: Nas Developer discovery API
  slug: nas-company-developer-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nas-company/openapi/nas-company-developer-discovery-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Nas Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Nas secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Nas
provider_slug: nas-company
scheme_count: 1
schemes:
- description: OAuth for the separate hosted MCP resource https://mcp.nas.com/mcp. Public discovery and supported onboarding calls are anonymous. Live tools/list declares current tool requirements; these scope names do not change existing backend role or business access checks.
  flows:
  - authorizationUrl: https://auth.nas.com/oauth/authorize
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://auth.nas.com/oauth/token
  name: NasMcpOAuth
  sources:
  - openapi/nas-company-openapi.json
  type: oauth2
slug: nas-company-authentication
source_filename: nas-company-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/nas-company-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: NasMcpOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://auth.nas.com/oauth/authorize\n    tokenUrl: https://auth.nas.com/oauth/token\n    scopes: 6\n  description: OAuth for the separate hosted MCP resource https://mcp.nas.com/mcp. Public discovery\n    and supported onboarding calls are anonymous. Live tools/list declares current tool requirements;\n    these scope names do not change existing backend role or business access checks.\n  sources:\n  - openapi/nas-company-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/nas-company/authentication/nas-company-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Artificial Intelligence
- Marketing
- Automation
- Software-as-a-Service
---
