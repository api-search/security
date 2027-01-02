---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lookupscout-com-account-api-openapi.yml
  format: yaml
  label: Lookupscout Account API
  slug: lookupscout-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookupscout-com/openapi/lookupscout-com-account-api-openapi.yml
- filename: lookupscout-com-bulk-jobs-api-openapi.yml
  format: yaml
  label: Lookupscout Bulk jobs API
  slug: lookupscout-com-bulk-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookupscout-com/openapi/lookupscout-com-bulk-jobs-api-openapi.yml
- filename: lookupscout-com-lookups-api-openapi.yml
  format: yaml
  label: Lookupscout Lookups API
  slug: lookupscout-com-lookups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookupscout-com/openapi/lookupscout-com-lookups-api-openapi.yml
- filename: lookupscout-com-webhooks-api-openapi.yml
  format: yaml
  label: Lookupscout Webhooks API
  slug: lookupscout-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lookupscout-com/openapi/lookupscout-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Lookupscout Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lookupscout secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Lookupscout
provider_slug: lookupscout-com
scheme_count: 1
schemes:
- description: 'Your API key: Authorization: Bearer sk_live_... Create one in the dashboard under API keys.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/lookupscout-com-openapi.json
  type: http
slug: lookupscout-com-authentication
source_filename: lookupscout-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/lookupscout-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Your API key: Authorization: Bearer sk_live_... Create one in the dashboard\n    under API keys.'\n  sources:\n  - openapi/lookupscout-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/lookupscout-com/authentication/lookupscout-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Phone Validation
- Email Verification
- IP Lookup
- Lead Generation
- Call teams
- SaaS founders
---
