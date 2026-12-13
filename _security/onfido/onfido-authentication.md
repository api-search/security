---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: onfido-addresses-api-openapi.yml
  format: yaml
  label: Onfido Addresses API
  slug: onfido-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-addresses-api-openapi.yml
- filename: onfido-applicants-api-openapi.yml
  format: yaml
  label: Onfido Applicants API
  slug: onfido-applicants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-applicants-api-openapi.yml
- filename: onfido-checks-api-openapi.yml
  format: yaml
  label: Onfido Checks API
  slug: onfido-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-checks-api-openapi.yml
- filename: onfido-documents-api-openapi.yml
  format: yaml
  label: Onfido Documents API
  slug: onfido-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-documents-api-openapi.yml
- filename: onfido-electronic-api-openapi.yml
  format: yaml
  label: Onfido Electronic API
  slug: onfido-electronic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-electronic-api-openapi.yml
- filename: onfido-extractions-api-openapi.yml
  format: yaml
  label: Onfido Extractions API
  slug: onfido-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-extractions-api-openapi.yml
- filename: onfido-live-api-openapi.yml
  format: yaml
  label: Onfido Live API
  slug: onfido-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-live-api-openapi.yml
- filename: onfido-motion-api-openapi.yml
  format: yaml
  label: Onfido Motion API
  slug: onfido-motion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-motion-api-openapi.yml
- filename: onfido-photos-api-openapi.yml
  format: yaml
  label: Onfido Photos API
  slug: onfido-photos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-photos-api-openapi.yml
- filename: onfido-pings-api-openapi.yml
  format: yaml
  label: Onfido Pings API
  slug: onfido-pings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-pings-api-openapi.yml
- filename: onfido-repeat-api-openapi.yml
  format: yaml
  label: Onfido Repeat API
  slug: onfido-repeat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-repeat-api-openapi.yml
- filename: onfido-reports-api-openapi.yml
  format: yaml
  label: Onfido Reports API
  slug: onfido-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-reports-api-openapi.yml
- filename: onfido-results-api-openapi.yml
  format: yaml
  label: Onfido Results API
  slug: onfido-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-results-api-openapi.yml
- filename: onfido-token-api-openapi.yml
  format: yaml
  label: Onfido Token API
  slug: onfido-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-token-api-openapi.yml
- filename: onfido-watchlist-api-openapi.yml
  format: yaml
  label: Onfido Watchlist API
  slug: onfido-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-watchlist-api-openapi.yml
- filename: onfido-webhooks-api-openapi.yml
  format: yaml
  label: Onfido Webhooks API
  slug: onfido-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-webhooks-api-openapi.yml
- filename: onfido-workflows-api-openapi.yml
  format: yaml
  label: Onfido Workflows API
  slug: onfido-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/onfido/openapi/onfido-workflows-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Onfido Authentication
name_suffix: Authentication
oauth_flows: []
overview: Onfido secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Onfido
provider_slug: onfido
scheme_count: 1
schemes:
- in: header
  name: Token
  parameter: Authorization
  sources:
  - openapi/onfido-addresses-api-openapi.yml
  - openapi/onfido-applicants-api-openapi.yml
  - openapi/onfido-checks-api-openapi.yml
  - openapi/onfido-documents-api-openapi.yml
  - openapi/onfido-electronic-api-openapi.yml
  - openapi/onfido-extractions-api-openapi.yml
  - openapi/onfido-live-api-openapi.yml
  - openapi/onfido-motion-api-openapi.yml
  - openapi/onfido-photos-api-openapi.yml
  - openapi/onfido-pings-api-openapi.yml
  - openapi/onfido-repeat-api-openapi.yml
  - openapi/onfido-reports-api-openapi.yml
  - openapi/onfido-results-api-openapi.yml
  - openapi/onfido-token-api-openapi.yml
  - openapi/onfido-watchlist-api-openapi.yml
  - openapi/onfido-webhooks-api-openapi.yml
  - openapi/onfido-workflows-api-openapi.yml
  type: apiKey
slug: onfido-authentication
source_filename: onfido-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: derived\nsource: openapi/onfido-addresses-api-openapi.yml, openapi/onfido-applicants-api-openapi.yml,\n  openapi/onfido-checks-api-openapi.yml, openapi/onfido-documents-api-openapi.yml, openapi/onfido-electronic-api-openapi.yml,\n  openapi/onfido-extractions-api-openapi.yml, openapi/onfido-live-api-openapi.yml, openapi/onfido-motion-api-openapi.yml,\n  openapi/onfido-photos-api-openapi.yml, openapi/onfido-pings-api-openapi.yml, openapi/onfido-repeat-api-openapi.yml,\n  openapi/onfido-reports-api-openapi.yml ...\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: Token\n  type: apiKey\n  in: header\n  parameter: Authorization\n  sources:\n  - openapi/onfido-addresses-api-openapi.yml\n  - openapi/onfido-applicants-api-openapi.yml\n  - openapi/onfido-checks-api-openapi.yml\n  - openapi/onfido-documents-api-openapi.yml\n  - openapi/onfido-electronic-api-openapi.yml\n  - openapi/onfido-extractions-api-openapi.yml\n  - openapi/onfido-live-api-openapi.yml\n\
  \  - openapi/onfido-motion-api-openapi.yml\n  - openapi/onfido-photos-api-openapi.yml\n  - openapi/onfido-pings-api-openapi.yml\n  - openapi/onfido-repeat-api-openapi.yml\n  - openapi/onfido-reports-api-openapi.yml\n  - openapi/onfido-results-api-openapi.yml\n  - openapi/onfido-token-api-openapi.yml\n  - openapi/onfido-watchlist-api-openapi.yml\n  - openapi/onfido-webhooks-api-openapi.yml\n  - openapi/onfido-workflows-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/onfido/authentication/onfido-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Authentication
- Identity
- Verification
- Identity Verification
- KYC
- Document Verification
- Biometrics
---
