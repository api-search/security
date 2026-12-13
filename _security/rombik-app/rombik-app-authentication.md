---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: rombik-app-cli-api-openapi.yml
  format: yaml
  label: rombik Cli API
  slug: rombik-app-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-cli-api-openapi.yml
- filename: rombik-app-me-api-openapi.yml
  format: yaml
  label: rombik Me API
  slug: rombik-app-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-me-api-openapi.yml
- filename: rombik-app-oauth-api-openapi.yml
  format: yaml
  label: rombik OAuth API
  slug: rombik-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-oauth-api-openapi.yml
- filename: rombik-app-openapi-json-api-openapi.yml
  format: yaml
  label: rombik Openapi.json API
  slug: rombik-app-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-openapi-json-api-openapi.yml
- filename: rombik-app-products-api-openapi.yml
  format: yaml
  label: rombik Products API
  slug: rombik-app-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-products-api-openapi.yml
- filename: rombik-app-r-api-openapi.yml
  format: yaml
  label: rombik R API
  slug: rombik-app-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-r-api-openapi.yml
- filename: rombik-app-render-api-openapi.yml
  format: yaml
  label: rombik Render API
  slug: rombik-app-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-render-api-openapi.yml
- filename: rombik-app-rombik-format-md-api-openapi.yml
  format: yaml
  label: rombik Rombik Format.md API
  slug: rombik-app-rombik-format-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-rombik-format-md-api-openapi.yml
- filename: rombik-app-skill-md-api-openapi.yml
  format: yaml
  label: rombik Skill.md API
  slug: rombik-app-skill-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-skill-md-api-openapi.yml
- filename: rombik-app-top-up-api-openapi.yml
  format: yaml
  label: rombik Top Up API
  slug: rombik-app-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rombik-app/openapi/rombik-app-top-up-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: rombik Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: rombik secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: rombik
provider_slug: rombik-app
scheme_count: 2
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/rombik-app-openapi.yml
  type: apiKey
- description: '«Увійти через rombik»: користувач дає згоду у своєму акаунті, а застосунок отримує ключ до API від його імені. PKCE S256 обов’язковий для клієнтів без секрета.'
  flows:
  - authorizationUrl: https://rombik.app/oauth/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://rombik.app/api/v1/oauth/token
  name: OAuth2
  sources:
  - openapi/rombik-app-openapi.yml
  type: oauth2
slug: rombik-app-authentication
source_filename: rombik-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/rombik-app-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/rombik-app-openapi.yml\n- name: OAuth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://rombik.app/oauth/authorize\n    tokenUrl: https://rombik.app/api/v1/oauth/token\n    scopes: 4\n  description: '«Увійти через rombik»: користувач дає згоду у своєму акаунті, а застосунок отримує\n    ключ до API від його імені. PKCE S256 обов’язковий для клієнтів без секрета.'\n  sources:\n  - openapi/rombik-app-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/rombik-app/authentication/rombik-app-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- CLI
- Telegram Bot
---
