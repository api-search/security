---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autorfp-ai-discovery-api-openapi.yml
  format: yaml
  label: AutoRFP.ai Discovery API
  slug: autorfp-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorfp-ai/openapi/autorfp-ai-discovery-api-openapi.yml
- filename: autorfp-ai-mcp-api-openapi.yml
  format: yaml
  label: AutoRFP.ai MCP API
  slug: autorfp-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autorfp-ai/openapi/autorfp-ai-mcp-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: AutoRFP.ai Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: AutoRFP.ai secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: AutoRFP.ai
provider_slug: autorfp-ai
scheme_count: 1
schemes:
- description: Authorization Code with PKCE. Access remains limited by the authorized user permissions.
  flows:
  - authorizationUrl: https://api.autorfp.ai/authorize
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://api.autorfp.ai/token
  name: oauth2
  sources:
  - openapi/autorfp-ai-openapi.json
  type: oauth2
slug: autorfp-ai-authentication
source_filename: autorfp-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/autorfp-ai-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.autorfp.ai/authorize\n    tokenUrl: https://api.autorfp.ai/token\n    scopes: 6\n  description: Authorization Code with PKCE. Access remains limited by the authorized user permissions.\n  sources:\n  - openapi/autorfp-ai-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/autorfp-ai/authentication/autorfp-ai-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Artificial Intelligence
- RFP
- Automation
- Software-as-a-Service
- Fintech
---
