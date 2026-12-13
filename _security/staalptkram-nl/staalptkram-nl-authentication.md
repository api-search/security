---
anonymous_access: false
api_key_in: []
api_specs:
- filename: staalptkram-nl-accounts-api-openapi.yml
  format: yaml
  label: staalptkram Accounts API
  slug: staalptkram-nl-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-accounts-api-openapi.yml
- filename: staalptkram-nl-deals-api-openapi.yml
  format: yaml
  label: staalptkram Deals API
  slug: staalptkram-nl-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-deals-api-openapi.yml
- filename: staalptkram-nl-events-api-openapi.yml
  format: yaml
  label: staalptkram Events API
  slug: staalptkram-nl-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-events-api-openapi.yml
- filename: staalptkram-nl-listings-api-openapi.yml
  format: yaml
  label: staalptkram Listings API
  slug: staalptkram-nl-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-listings-api-openapi.yml
- filename: staalptkram-nl-meta-api-openapi.yml
  format: yaml
  label: staalptkram Meta API
  slug: staalptkram-nl-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-meta-api-openapi.yml
- filename: staalptkram-nl-responses-api-openapi.yml
  format: yaml
  label: staalptkram Responses API
  slug: staalptkram-nl-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-responses-api-openapi.yml
- filename: staalptkram-nl-tasks-api-openapi.yml
  format: yaml
  label: staalptkram Tasks API
  slug: staalptkram-nl-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-tasks-api-openapi.yml
- filename: staalptkram-nl-tokens-api-openapi.yml
  format: yaml
  label: staalptkram Tokens API
  slug: staalptkram-nl-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staalptkram-nl/openapi/staalptkram-nl-tokens-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: staalptkram Authentication
name_suffix: Authentication
oauth_flows: []
overview: staalptkram secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: staalptkram
provider_slug: staalptkram-nl
scheme_count: 1
schemes:
- description: 'API key spk_... from POST /accounts. Alternatives: header X-API-Key, or ?key= query parameter.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/staalptkram-nl-openapi.yml
  type: http
slug: staalptkram-nl-authentication
source_filename: staalptkram-nl-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/staalptkram-nl-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key spk_... from POST /accounts. Alternatives: header X-API-Key, or ?key=\n    query parameter.'\n  sources:\n  - openapi/staalptkram-nl-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/staalptkram-nl/authentication/staalptkram-nl-authentication.yml
summary_line: http · 1 scheme
tags:
- Marketplace
- Artificial Intelligence
- Agents
- Tokens
- Dutch
---
