---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: quotewise-io-assertions-api-openapi.yml
  format: yaml
  label: Quotewise Assertions API
  slug: quotewise-io-assertions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-assertions-api-openapi.yml
- filename: quotewise-io-auth-api-openapi.yml
  format: yaml
  label: Quotewise Auth API
  slug: quotewise-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-auth-api-openapi.yml
- filename: quotewise-io-collections-api-openapi.yml
  format: yaml
  label: Quotewise Collections API
  slug: quotewise-io-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-collections-api-openapi.yml
- filename: quotewise-io-curation-api-openapi.yml
  format: yaml
  label: Quotewise Curation API
  slug: quotewise-io-curation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-curation-api-openapi.yml
- filename: quotewise-io-errors-api-openapi.yml
  format: yaml
  label: Quotewise Errors API
  slug: quotewise-io-errors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-errors-api-openapi.yml
- filename: quotewise-io-moderation-api-openapi.yml
  format: yaml
  label: Quotewise Moderation API
  slug: quotewise-io-moderation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-moderation-api-openapi.yml
- filename: quotewise-io-originators-api-openapi.yml
  format: yaml
  label: Quotewise Originators API
  slug: quotewise-io-originators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-originators-api-openapi.yml
- filename: quotewise-io-quote-relations-api-openapi.yml
  format: yaml
  label: Quotewise Quote Relations API
  slug: quotewise-io-quote-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-quote-relations-api-openapi.yml
- filename: quotewise-io-quotes-api-openapi.yml
  format: yaml
  label: Quotewise Quotes API
  slug: quotewise-io-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-quotes-api-openapi.yml
- filename: quotewise-io-relations-api-openapi.yml
  format: yaml
  label: Quotewise Relations API
  slug: quotewise-io-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-relations-api-openapi.yml
- filename: quotewise-io-subscription-api-openapi.yml
  format: yaml
  label: Quotewise Subscription API
  slug: quotewise-io-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-subscription-api-openapi.yml
- filename: quotewise-io-tags-api-openapi.yml
  format: yaml
  label: Quotewise Tags API
  slug: quotewise-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-tags-api-openapi.yml
- filename: quotewise-io-tokens-api-openapi.yml
  format: yaml
  label: Quotewise Tokens API
  slug: quotewise-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-tokens-api-openapi.yml
- filename: quotewise-io-user-api-openapi.yml
  format: yaml
  label: Quotewise User API
  slug: quotewise-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotewise-io/openapi/quotewise-io-user-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Quotewise Authentication
name_suffix: Authentication
oauth_flows: []
overview: Quotewise secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Quotewise
provider_slug: quotewise-io
scheme_count: 2
schemes:
- in: cookie
  name: cookieAuth
  parameter: sessionid
  sources:
  - openapi/quotewise-io-openapi.yml
  type: apiKey
- bearerFormat: APIToken
  description: API Token authentication. Generate tokens at /account/tokens/ or via device flow at /oauth/device/. Tokens are prefixed with 'qw_'.
  name: APITokenAuthentication
  scheme: bearer
  sources:
  - openapi/quotewise-io-openapi.yml
  type: http
slug: quotewise-io-authentication
source_filename: quotewise-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/quotewise-io-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: sessionid\n  sources:\n  - openapi/quotewise-io-openapi.yml\n- name: APITokenAuthentication\n  type: http\n  scheme: bearer\n  bearerFormat: APIToken\n  description: API Token authentication. Generate tokens at /account/tokens/ or via device flow\n    at /oauth/device/. Tokens are prefixed with 'qw_'.\n  sources:\n  - openapi/quotewise-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/quotewise-io/authentication/quotewise-io-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Quote Search
- Semantic Search
- Artificial Intelligence
- OpenAPI
- Data Platform
---
