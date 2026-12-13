---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sectora-io-sca-api-openapi.yml
  format: yaml
  label: Sectora SCA API
  slug: sectora-io-sca-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-sca-api-openapi.yml
- filename: sectora-io-scans-api-openapi.yml
  format: yaml
  label: Sectora Scans API
  slug: sectora-io-scans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-scans-api-openapi.yml
- filename: sectora-io-secrets-api-openapi.yml
  format: yaml
  label: Sectora Secrets API
  slug: sectora-io-secrets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-secrets-api-openapi.yml
- filename: sectora-io-vulnerabilities-api-openapi.yml
  format: yaml
  label: Sectora Vulnerabilities API
  slug: sectora-io-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sectora-io/openapi/sectora-io-vulnerabilities-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Sectora Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sectora secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Sectora
provider_slug: sectora-io
scheme_count: 1
schemes:
- bearerFormat: API Key
  description: 'API key generated from the Sectora dashboard (Settings > API Keys).

    Keys are prefixed with `sk_live_` for production or `sk_test_` for staging.'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/sectora-io-openapi.yml
  type: http
slug: sectora-io-authentication
source_filename: sectora-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/sectora-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API Key\n  description: |-\n    API key generated from the Sectora dashboard (Settings > API Keys).\n    Keys are prefixed with `sk_live_` for production or `sk_test_` for staging.\n  sources:\n  - openapi/sectora-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/sectora-io/authentication/sectora-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Application Security
- SAST
- DAST
- WAF
- Browser Shield
- Supply Chain Security
- API Security
- Threat Intelligence
---
