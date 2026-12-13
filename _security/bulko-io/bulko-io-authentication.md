---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bulko-io-account-api-openapi.yml
  format: yaml
  label: Bulko Account API
  slug: bulko-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-account-api-openapi.yml
- filename: bulko-io-campaigns-api-openapi.yml
  format: yaml
  label: Bulko Campaigns API
  slug: bulko-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-campaigns-api-openapi.yml
- filename: bulko-io-email-verifier-api-openapi.yml
  format: yaml
  label: Bulko Email Verifier API
  slug: bulko-io-email-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-email-verifier-api-openapi.yml
- filename: bulko-io-replies-api-openapi.yml
  format: yaml
  label: Bulko Replies API
  slug: bulko-io-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-replies-api-openapi.yml
- filename: bulko-io-smtp-access-api-openapi.yml
  format: yaml
  label: Bulko SMTP Access API
  slug: bulko-io-smtp-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-smtp-access-api-openapi.yml
- filename: bulko-io-subscribers-api-openapi.yml
  format: yaml
  label: Bulko Subscribers API
  slug: bulko-io-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-subscribers-api-openapi.yml
- filename: bulko-io-suppressions-api-openapi.yml
  format: yaml
  label: Bulko Suppressions API
  slug: bulko-io-suppressions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-suppressions-api-openapi.yml
- filename: bulko-io-webhooks-api-openapi.yml
  format: yaml
  label: Bulko Webhooks API
  slug: bulko-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulko-io/openapi/bulko-io-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Bulko Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bulko secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Bulko
provider_slug: bulko-io
scheme_count: 1
schemes:
- bearerFormat: Bulko API key
  description: API key beginning with `bulko_live_`.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/bulko-io-openapi.yaml
  type: http
slug: bulko-io-authentication
source_filename: bulko-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: derived\nsource: openapi/bulko-io-openapi.yaml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Bulko API key\n  description: API key beginning with `bulko_live_`.\n  sources:\n  - openapi/bulko-io-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/bulko-io/authentication/bulko-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Email
- B2B
- Marketing
---
