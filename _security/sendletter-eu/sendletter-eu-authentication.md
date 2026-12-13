---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sendletter-eu-addresses-api-openapi.yml
  format: yaml
  label: SendLetter Addresses API
  slug: sendletter-eu-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-addresses-api-openapi.yml
- filename: sendletter-eu-invoices-api-openapi.yml
  format: yaml
  label: SendLetter Invoices API
  slug: sendletter-eu-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-invoices-api-openapi.yml
- filename: sendletter-eu-letters-api-openapi.yml
  format: yaml
  label: SendLetter Letters API
  slug: sendletter-eu-letters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-letters-api-openapi.yml
- filename: sendletter-eu-pricing-api-openapi.yml
  format: yaml
  label: SendLetter Pricing API
  slug: sendletter-eu-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-pricing-api-openapi.yml
- filename: sendletter-eu-webhooks-api-openapi.yml
  format: yaml
  label: SendLetter Webhooks API
  slug: sendletter-eu-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sendletter-eu/openapi/sendletter-eu-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SendLetter Authentication
name_suffix: Authentication
oauth_flows: []
overview: SendLetter secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SendLetter
provider_slug: sendletter-eu
scheme_count: 1
schemes:
- description: 'An API key from the account area, sent as `Authorization: Bearer <key>`. Keys beginning `sk_test_` run the whole lifecycle without printing, posting or charging anything; keys beginning `sk_live_` post real letters and spend real credit.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/sendletter-eu-openapi.json
  type: http
slug: sendletter-eu-authentication
source_filename: sendletter-eu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sendletter-eu-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'An API key from the account area, sent as `Authorization: Bearer <key>`. Keys\n    beginning `sk_test_` run the whole lifecycle without printing, posting or charging anything;\n    keys beginning `sk_live_` post real letters and spend real credit.'\n  sources:\n  - openapi/sendletter-eu-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/sendletter-eu/authentication/sendletter-eu-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Online Service
- Letter
- Europe
---
