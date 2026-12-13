---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sightkick-so-account-api-openapi.yml
  format: yaml
  label: Sightkick Account API
  slug: sightkick-so-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightkick-so/openapi/sightkick-so-account-api-openapi.yml
- filename: sightkick-so-catalog-api-openapi.yml
  format: yaml
  label: Sightkick Catalog API
  slug: sightkick-so-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightkick-so/openapi/sightkick-so-catalog-api-openapi.yml
- filename: sightkick-so-changes-api-openapi.yml
  format: yaml
  label: Sightkick Changes API
  slug: sightkick-so-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightkick-so/openapi/sightkick-so-changes-api-openapi.yml
- filename: sightkick-so-reads-api-openapi.yml
  format: yaml
  label: Sightkick Reads API
  slug: sightkick-so-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightkick-so/openapi/sightkick-so-reads-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sightkick Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sightkick secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sightkick
provider_slug: sightkick-so
scheme_count: 1
schemes:
- bearerFormat: sightkick_…
  description: A workspace API key, made by an admin under Settings → Agents.
  name: apiKey
  scheme: bearer
  sources:
  - openapi/sightkick-so-openapi.json
  type: http
slug: sightkick-so-authentication
source_filename: sightkick-so-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sightkick-so-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: sightkick_…\n  description: A workspace API key, made by an admin under Settings → Agents.\n  sources:\n  - openapi/sightkick-so-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sightkick-so/authentication/sightkick-so-authentication.yml
summary_line: http · 1 scheme
tags:
- SEO
- AI Agents
- Keyword Research
- Content Publishing
- Geo
- Search Visibility
---
