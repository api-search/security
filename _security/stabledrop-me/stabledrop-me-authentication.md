---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: stabledrop-me-authorization-api-openapi.yml
  format: yaml
  label: Stabledrop Authorization API
  slug: stabledrop-me-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-authorization-api-openapi.yml
- filename: stabledrop-me-escrow-api-openapi.yml
  format: yaml
  label: Stabledrop Escrow API
  slug: stabledrop-me-escrow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-escrow-api-openapi.yml
- filename: stabledrop-me-health-api-openapi.yml
  format: yaml
  label: Stabledrop Health API
  slug: stabledrop-me-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-health-api-openapi.yml
- filename: stabledrop-me-parties-api-openapi.yml
  format: yaml
  label: Stabledrop Parties API
  slug: stabledrop-me-parties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-parties-api-openapi.yml
- filename: stabledrop-me-prepare-api-openapi.yml
  format: yaml
  label: Stabledrop Prepare API
  slug: stabledrop-me-prepare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-prepare-api-openapi.yml
- filename: stabledrop-me-request-api-openapi.yml
  format: yaml
  label: Stabledrop Request API
  slug: stabledrop-me-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-request-api-openapi.yml
- filename: stabledrop-me-requests-api-openapi.yml
  format: yaml
  label: Stabledrop Requests API
  slug: stabledrop-me-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-requests-api-openapi.yml
- filename: stabledrop-me-reserve-api-openapi.yml
  format: yaml
  label: Stabledrop Reserve API
  slug: stabledrop-me-reserve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-reserve-api-openapi.yml
- filename: stabledrop-me-settle-api-openapi.yml
  format: yaml
  label: Stabledrop Settle API
  slug: stabledrop-me-settle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-settle-api-openapi.yml
- filename: stabledrop-me-well-known-api-openapi.yml
  format: yaml
  label: Stabledrop .well Known API
  slug: stabledrop-me-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stabledrop-me/openapi/stabledrop-me-well-known-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Stabledrop Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stabledrop secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Stabledrop
provider_slug: stabledrop-me
scheme_count: 2
schemes:
- description: An API access key (`sd_access_…`, from the site's /myAPIAccessCode page), a merchant API key (`sd_live_…`, created on the site under API keys), or a signed-in user's session token.
  name: Bearer
  scheme: bearer
  sources:
  - openapi/stabledrop-me-openapi.json
  type: http
- description: A signed-in user's session, as the site's browser sends it.
  in: cookie
  name: Session cookie
  parameter: AUTH-TOKEN
  sources:
  - openapi/stabledrop-me-openapi.json
  type: apiKey
slug: stabledrop-me-authentication
source_filename: stabledrop-me-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/stabledrop-me-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: Bearer\n  type: http\n  scheme: bearer\n  description: An API access key (`sd_access_…`, from the site's /myAPIAccessCode page), a merchant\n    API key (`sd_live_…`, created on the site under API keys), or a signed-in user's session\n    token.\n  sources:\n  - openapi/stabledrop-me-openapi.json\n- name: Session cookie\n  type: apiKey\n  in: cookie\n  parameter: AUTH-TOKEN\n  description: A signed-in user's session, as the site's browser sends it.\n  sources:\n  - openapi/stabledrop-me-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/stabledrop-me/authentication/stabledrop-me-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Payments
- Fintech
- Escrow
---
