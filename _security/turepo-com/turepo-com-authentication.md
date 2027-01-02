---
anonymous_access: false
api_key_in: []
api_specs:
- filename: turepo-com-alertas-sub-api-openapi.yml
  format: yaml
  label: Tu Repo Alertas Sub API
  slug: turepo-com-alertas-sub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turepo-com/openapi/turepo-com-alertas-sub-api-openapi.yml
- filename: turepo-com-perfil-api-openapi.yml
  format: yaml
  label: Tu Repo Perfil API
  slug: turepo-com-perfil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turepo-com/openapi/turepo-com-perfil-api-openapi.yml
- filename: turepo-com-tasas-api-openapi.yml
  format: yaml
  label: Tu Repo Tasas API
  slug: turepo-com-tasas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/turepo-com/openapi/turepo-com-tasas-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Tu Repo Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Tu Repo secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Tu Repo
provider_slug: turepo-com
scheme_count: 1
schemes:
- description: OAuth 2.0 Authorization Code flow (via Supabase Auth / Google) used ONLY for user-owned payment profiles and synced collections. Public rate endpoints (/api/tasas, /api/v1/tasas, /mcp) require no authentication.
  flows:
  - authorizationUrl: https://lheknlauezomlmjiivsb.supabase.co/auth/v1/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://lheknlauezomlmjiivsb.supabase.co/auth/v1/token
  name: oauth2
  sources:
  - openapi/turepo-com-openapi.json
  type: oauth2
slug: turepo-com-authentication
source_filename: turepo-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/turepo-com-openapi.json\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://lheknlauezomlmjiivsb.supabase.co/auth/v1/authorize\n    tokenUrl: https://lheknlauezomlmjiivsb.supabase.co/auth/v1/token\n    scopes: 4\n  description: OAuth 2.0 Authorization Code flow (via Supabase Auth / Google) used ONLY for\n    user-owned payment profiles and synced collections. Public rate endpoints (/api/tasas, /api/v1/tasas,\n    /mcp) require no authentication.\n  sources:\n  - openapi/turepo-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/turepo-com/authentication/turepo-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Exchange Rate
- Venezuela
- Finance
---
