---
anonymous_access: false
api_key_in: []
api_specs:
- filename: valuedge-mcp-api-openapi.yml
  format: yaml
  label: ValuEdge MCP API
  slug: valuedge-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuedge/openapi/valuedge-mcp-api-openapi.yml
- filename: valuedge-well-known-api-openapi.yml
  format: yaml
  label: ValuEdge .well Known API
  slug: valuedge-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuedge/openapi/valuedge-well-known-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ValuEdge Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: ValuEdge secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: ValuEdge
provider_slug: valuedge
scheme_count: 1
schemes:
- flows:
  - authorizationUrl: https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/token
  name: valuedgeOAuth
  sources:
  - openapi/valuedge-openapi.yml
  type: oauth2
slug: valuedge-authentication
source_filename: valuedge-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: derived\nsource: openapi/valuedge-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: valuedgeOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/authorize\n    tokenUrl: https://axmttnzfvzsfhcruhmce.supabase.co/auth/v1/oauth/token\n    scopes: 2\n  sources:\n  - openapi/valuedge-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/valuedge/authentication/valuedge-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Valuation
- Portfolio Tracking
- Stock Screener
---
