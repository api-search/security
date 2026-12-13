---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tnt-audit-com-signup-api-openapi.yml
  format: yaml
  label: TNT House Signup API
  slug: tnt-audit-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-signup-api-openapi.yml
- filename: tnt-audit-com-token-risk-api-openapi.yml
  format: yaml
  label: TNT House Token Risk API
  slug: tnt-audit-com-token-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-token-risk-api-openapi.yml
- filename: tnt-audit-com-trial-api-openapi.yml
  format: yaml
  label: TNT House Trial API
  slug: tnt-audit-com-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-trial-api-openapi.yml
- filename: tnt-audit-com-webhooks-api-openapi.yml
  format: yaml
  label: TNT House Webhooks API
  slug: tnt-audit-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tnt-audit-com/openapi/tnt-audit-com-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: TNT House Authentication
name_suffix: Authentication
oauth_flows: []
overview: TNT House secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: TNT House
provider_slug: tnt-audit-com
scheme_count: 1
schemes:
- description: 'API key from https://www.tnt-audit.com/risk-api, sent as: Authorization: Bearer tnt_sk_...'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/tnt-audit-com-openapi.json
  type: http
slug: tnt-audit-com-authentication
source_filename: tnt-audit-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/tnt-audit-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key from https://www.tnt-audit.com/risk-api, sent as: Authorization: Bearer\n    tnt_sk_...'\n  sources:\n  - openapi/tnt-audit-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/tnt-audit-com/authentication/tnt-audit-com-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Audits
- Token Audits
- Solana
- DAO
---
