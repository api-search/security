---
anonymous_access: false
api_key_in: []
api_specs:
- filename: spytrend-com-ads-api-openapi.yml
  format: yaml
  label: Spytrend Ads API
  slug: spytrend-com-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-ads-api-openapi.yml
- filename: spytrend-com-entities-api-openapi.yml
  format: yaml
  label: Spytrend Entities API
  slug: spytrend-com-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-entities-api-openapi.yml
- filename: spytrend-com-trends-api-openapi.yml
  format: yaml
  label: Spytrend Trends API
  slug: spytrend-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spytrend-com/openapi/spytrend-com-trends-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Spytrend Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Spytrend secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Spytrend
provider_slug: spytrend-com
scheme_count: 1
schemes:
- description: 'OAuth 2.1 + PKCE. Metadata: https://mcp.spytrend.com/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://mcp.spytrend.com/oauth2/auth
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://mcp.spytrend.com/oauth2/token
  name: oauth2
  sources:
  - openapi/spytrend-com-api-openapi.yml
  - openapi/spytrend-com-openapi.yml
  type: oauth2
slug: spytrend-com-authentication
source_filename: spytrend-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/spytrend-com-api-openapi.yml, openapi/spytrend-com-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.spytrend.com/oauth2/auth\n    tokenUrl: https://mcp.spytrend.com/oauth2/token\n    scopes: 1\n  description: 'OAuth 2.1 + PKCE. Metadata: https://mcp.spytrend.com/.well-known/oauth-authorization-server'\n  sources:\n  - openapi/spytrend-com-api-openapi.yml\n  - openapi/spytrend-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/spytrend-com/authentication/spytrend-com-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Ad research
- Media Buying
- Ad Spy
- Content AI
- Influencer Data
- E-commerce Intelligence
- Search arbitrage
- Startup Intelligence
---
