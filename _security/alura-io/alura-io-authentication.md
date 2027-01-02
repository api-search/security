---
anonymous_access: false
api_key_in: []
api_specs:
- filename: alura-io-etsy-api-openapi.yml
  format: yaml
  label: Alura Etsy API
  slug: alura-io-etsy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-etsy-api-openapi.yml
- filename: alura-io-events-api-openapi.yml
  format: yaml
  label: Alura Events API
  slug: alura-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-events-api-openapi.yml
- filename: alura-io-me-api-openapi.yml
  format: yaml
  label: Alura Me API
  slug: alura-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-me-api-openapi.yml
- filename: alura-io-research-api-openapi.yml
  format: yaml
  label: Alura Research API
  slug: alura-io-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-research-api-openapi.yml
- filename: alura-io-usage-api-openapi.yml
  format: yaml
  label: Alura Usage API
  slug: alura-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-usage-api-openapi.yml
- filename: alura-io-webhooks-api-openapi.yml
  format: yaml
  label: Alura Webhooks API
  slug: alura-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-webhooks-api-openapi.yml
- filename: alura-io-workspace-api-openapi.yml
  format: yaml
  label: Alura Workspace API
  slug: alura-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alura-io/openapi/alura-io-workspace-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Alura Authentication
name_suffix: Authentication
oauth_flows: []
overview: Alura secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Alura
provider_slug: alura-io
scheme_count: 1
schemes:
- description: 'An API key: `Authorization: Bearer alura_sk_...`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/alura-io-openapi.yml
  type: http
slug: alura-io-authentication
source_filename: alura-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: derived\nsource: openapi/alura-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'An API key: `Authorization: Bearer alura_sk_...`.'\n  sources:\n  - openapi/alura-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/alura-io/authentication/alura-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Etsy
- E-Commerce
- Market Research
- Seller Tools
- Analytics
- Keyword Research
- MCP
---
