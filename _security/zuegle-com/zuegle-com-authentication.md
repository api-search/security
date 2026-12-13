---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: zuegle-com-admin-api-openapi.yml
  format: yaml
  label: Zügle Admin API
  slug: zuegle-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-admin-api-openapi.yml
- filename: zuegle-com-ads-api-openapi.yml
  format: yaml
  label: Zügle Ads API
  slug: zuegle-com-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-ads-api-openapi.yml
- filename: zuegle-com-auth-api-openapi.yml
  format: yaml
  label: Zügle Auth API
  slug: zuegle-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-auth-api-openapi.yml
- filename: zuegle-com-experiences-api-openapi.yml
  format: yaml
  label: Zügle Experiences API
  slug: zuegle-com-experiences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-experiences-api-openapi.yml
- filename: zuegle-com-listings-api-openapi.yml
  format: yaml
  label: Zügle Listings API
  slug: zuegle-com-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-listings-api-openapi.yml
- filename: zuegle-com-municipalities-api-openapi.yml
  format: yaml
  label: Zügle Municipalities API
  slug: zuegle-com-municipalities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-municipalities-api-openapi.yml
- filename: zuegle-com-org-api-openapi.yml
  format: yaml
  label: Zügle Org API
  slug: zuegle-com-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-org-api-openapi.yml
- filename: zuegle-com-privacy-api-openapi.yml
  format: yaml
  label: Zügle Privacy API
  slug: zuegle-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-privacy-api-openapi.yml
- filename: zuegle-com-system-api-openapi.yml
  format: yaml
  label: Zügle System API
  slug: zuegle-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-system-api-openapi.yml
- filename: zuegle-com-tax-api-openapi.yml
  format: yaml
  label: Zügle Tax API
  slug: zuegle-com-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zuegle-com/openapi/zuegle-com-tax-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Zügle Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zügle secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Zügle
provider_slug: zuegle-com
scheme_count: 1
schemes:
- description: 64-hex-character session token set as an HttpOnly, SameSite=Strict cookie by POST /api/auth/login. Routes NOT in the guest-mode public set return 401 with code SESSION_EXPIRED when it is missing or invalid.
  in: cookie
  name: cookieAuth
  parameter: zugle_session
  sources:
  - openapi/zuegle-com-openapi.yaml
  type: apiKey
slug: zuegle-com-authentication
source_filename: zuegle-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/zuegle-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - cookie\nschemes:\n- name: cookieAuth\n  type: apiKey\n  in: cookie\n  parameter: zugle_session\n  description: 64-hex-character session token set as an HttpOnly, SameSite=Strict cookie by\n    POST /api/auth/login. Routes NOT in the guest-mode public set return 401 with code SESSION_EXPIRED\n    when it is missing or invalid.\n  sources:\n  - openapi/zuegle-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/zuegle-com/authentication/zuegle-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Real Estate
- Finance
- Relocation
- Swiss
---
