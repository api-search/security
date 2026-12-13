---
anonymous_access: false
api_key_in: []
api_specs:
- filename: awen-billing-api-openapi.yml
  format: yaml
  label: Awen Billing API
  slug: awen-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-billing-api-openapi.yml
- filename: awen-create-api-openapi.yml
  format: yaml
  label: Awen Create API
  slug: awen-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-create-api-openapi.yml
- filename: awen-key-api-openapi.yml
  format: yaml
  label: Awen Key API
  slug: awen-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-key-api-openapi.yml
- filename: awen-organise-api-openapi.yml
  format: yaml
  label: Awen Organise API
  slug: awen-organise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-organise-api-openapi.yml
- filename: awen-read-api-openapi.yml
  format: yaml
  label: Awen Read API
  slug: awen-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awen/openapi/awen-read-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Awen Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Awen secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Awen
provider_slug: awen
scheme_count: 2
schemes:
- description: 'An API key from Settings → Connected apps → API keys, sent as `Authorization: Bearer awen_sk_…`. Keep it on a server: a request from a web page is refused. Static keys do not support `awen:billing`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/awen-openapi.json
  type: http
- description: An opaque OAuth 2.0 access token bound to `<app>/api/v1` via RFC 8707 resource indicator (discover endpoints at `/.well-known/oauth-protected-resource/api/v1`). Required for Owner-only `awen:billing` operations.
  flows:
  - authorizationUrl: https://app.awen.ai/oauth/authorize?resource=https%3A%2F%2Fapp.awen.ai%2Fapi%2Fv1
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://app.awen.ai/oauth/token
  name: oauth
  sources:
  - openapi/awen-openapi.json
  type: oauth2
slug: awen-authentication
source_filename: awen-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/awen-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'An API key from Settings → Connected apps → API keys, sent as `Authorization:\n    Bearer awen_sk_…`. Keep it on a server: a request from a web page is refused. Static keys\n    do not support `awen:billing`.'\n  sources:\n  - openapi/awen-openapi.json\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.awen.ai/oauth/authorize?resource=https%3A%2F%2Fapp.awen.ai%2Fapi%2Fv1\n    tokenUrl: https://app.awen.ai/oauth/token\n    scopes: 4\n  description: An opaque OAuth 2.0 access token bound to `<app>/api/v1` via RFC 8707 resource\n    indicator (discover endpoints at `/.well-known/oauth-protected-resource/api/v1`). Required\n    for Owner-only `awen:billing` operations.\n  sources:\n  - openapi/awen-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/awen/authentication/awen-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Artificial Intelligence
- Visual Creation
- Creative Tools
- Software-as-a-Service
- Y Combinator
---
