---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: don-schema-register-openapi.json
  format: json
  label: Schema-register API
  slug: schema-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developer-overheid-nl/openapi/don-schema-register-openapi.json
- filename: don-tools-api-openapi.yaml
  format: yaml
  label: Tools API
  slug: tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/developer-overheid-nl/openapi/don-tools-api-openapi.yaml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Dutch Government API Register Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Dutch Government API Register secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Dutch Government API Register
provider_slug: developer-overheid-nl
scheme_count: 2
schemes:
- description: Read-only API keys for public endpoints can be requested at https://apis.developer.overheid.nl/apis/key-aanvragen.
  in: header
  name: apiKey
  parameter: X-Api-Key
  sources:
  - openapi/don-schema-register-openapi.json
  - openapi/don-tools-api-openapi.yaml
  type: apiKey
- flows:
  - flow: clientCredentials
    scopes: 4
    tokenUrl: https://auth.developer.overheid.nl/realms/don/protocol/openid-connect/token
  name: clientCredentials
  sources:
  - openapi/don-schema-register-openapi.json
  - openapi/don-tools-api-openapi.yaml
  type: oauth2
slug: developer-overheid-nl-authentication
source_filename: developer-overheid-nl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/don-schema-register-openapi.json, openapi/don-tools-api-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Read-only API keys for public endpoints can be requested at https://apis.developer.overheid.nl/apis/key-aanvragen.\n  sources:\n  - openapi/don-schema-register-openapi.json\n  - openapi/don-tools-api-openapi.yaml\n- name: clientCredentials\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://auth.developer.overheid.nl/realms/don/protocol/openid-connect/token\n    scopes: 4\n  sources:\n  - openapi/don-schema-register-openapi.json\n  - openapi/don-tools-api-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/developer-overheid-nl/authentication/developer-overheid-nl-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Government
- Netherlands
- Open Data
- Transparency
---
