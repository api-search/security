---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: lotstech-com-account-api-openapi.yml
  format: yaml
  label: LotsTech Account API
  slug: lotstech-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotstech-com/openapi/lotstech-com-account-api-openapi.yml
- filename: lotstech-com-billing-api-openapi.yml
  format: yaml
  label: LotsTech Billing API
  slug: lotstech-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotstech-com/openapi/lotstech-com-billing-api-openapi.yml
- filename: lotstech-com-credits-api-openapi.yml
  format: yaml
  label: LotsTech Credits API
  slug: lotstech-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lotstech-com/openapi/lotstech-com-credits-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: LotsTech Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: LotsTech secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: LotsTech
provider_slug: lotstech-com
scheme_count: 3
schemes:
- description: An API key from https://www.lotstech.com/api, or an OAuth access token.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/lotstech-com-openapi.json
  type: http
- description: An API key from https://www.lotstech.com/api.
  in: header
  name: apiKeyHeader
  parameter: X-API-Key
  sources:
  - openapi/lotstech-com-openapi.json
  type: apiKey
- description: 'OAuth 2.1 with PKCE. Clients register dynamically: see /.well-known/oauth-authorization-server.'
  flows:
  - authorizationUrl: https://api.lotstech.com/api/oauth/authorize
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://api.lotstech.com/api/oauth/token
  name: oauth2
  sources:
  - openapi/lotstech-com-openapi.json
  type: oauth2
slug: lotstech-com-authentication
source_filename: lotstech-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-08'\nmethod: derived\nsource: openapi/lotstech-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: An API key from https://www.lotstech.com/api, or an OAuth access token.\n  sources:\n  - openapi/lotstech-com-openapi.json\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: An API key from https://www.lotstech.com/api.\n  sources:\n  - openapi/lotstech-com-openapi.json\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.lotstech.com/api/oauth/authorize\n    tokenUrl: https://api.lotstech.com/api/oauth/token\n    scopes: 6\n  description: 'OAuth 2.1 with PKCE. Clients register dynamically: see /.well-known/oauth-authorization-server.'\n  sources:\n  - openapi/lotstech-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/lotstech-com/authentication/lotstech-com-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- AI Business Software
- Small Business
- Founder
- CRM
- Invoicing
---
