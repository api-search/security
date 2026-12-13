---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roamzy-io-anon-session-api-openapi.yml
  format: yaml
  label: Roamzy Anon Session API
  slug: roamzy-io-anon-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-anon-session-api-openapi.yml
- filename: roamzy-io-catalog-api-openapi.yml
  format: yaml
  label: Roamzy Catalog API
  slug: roamzy-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-catalog-api-openapi.yml
- filename: roamzy-io-claim-api-openapi.yml
  format: yaml
  label: Roamzy Claim API
  slug: roamzy-io-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-claim-api-openapi.yml
- filename: roamzy-io-compatible-devices-json-api-openapi.yml
  format: yaml
  label: Roamzy Compatible Devices.json API
  slug: roamzy-io-compatible-devices-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-compatible-devices-json-api-openapi.yml
- filename: roamzy-io-countries-api-openapi.yml
  format: yaml
  label: Roamzy Countries API
  slug: roamzy-io-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-countries-api-openapi.yml
- filename: roamzy-io-esims-api-openapi.yml
  format: yaml
  label: Roamzy Esims API
  slug: roamzy-io-esims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-esims-api-openapi.yml
- filename: roamzy-io-estimate-api-openapi.yml
  format: yaml
  label: Roamzy Estimate API
  slug: roamzy-io-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-estimate-api-openapi.yml
- filename: roamzy-io-faq-json-api-openapi.yml
  format: yaml
  label: Roamzy Faq.json API
  slug: roamzy-io-faq-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-faq-json-api-openapi.yml
- filename: roamzy-io-health-api-openapi.yml
  format: yaml
  label: Roamzy Health API
  slug: roamzy-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-health-api-openapi.yml
- filename: roamzy-io-me-api-openapi.yml
  format: yaml
  label: Roamzy Me API
  slug: roamzy-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-me-api-openapi.yml
- filename: roamzy-io-orders-api-openapi.yml
  format: yaml
  label: Roamzy Orders API
  slug: roamzy-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-orders-api-openapi.yml
- filename: roamzy-io-payment-options-api-openapi.yml
  format: yaml
  label: Roamzy Payment Options API
  slug: roamzy-io-payment-options-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-payment-options-api-openapi.yml
- filename: roamzy-io-referral-api-openapi.yml
  format: yaml
  label: Roamzy Referral API
  slug: roamzy-io-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-referral-api-openapi.yml
- filename: roamzy-io-status-api-openapi.yml
  format: yaml
  label: Roamzy Status API
  slug: roamzy-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-status-api-openapi.yml
- filename: roamzy-io-support-api-openapi.yml
  format: yaml
  label: Roamzy Support API
  slug: roamzy-io-support-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roamzy-io/openapi/roamzy-io-support-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Roamzy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Roamzy secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Roamzy
provider_slug: roamzy-io
scheme_count: 1
schemes:
- bearerFormat: rk_live_<base64url>
  description: API token issued in the user dashboard. Format `rk_live_<32-char-base64url>`. Shown once on creation; only SHA-256 hash is stored server-side.
  name: bearer
  scheme: bearer
  sources:
  - openapi/roamzy-io-openapi.yml
  type: http
slug: roamzy-io-authentication
source_filename: roamzy-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: derived\nsource: openapi/roamzy-io-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: rk_live_<base64url>\n  description: API token issued in the user dashboard. Format `rk_live_<32-char-base64url>`.\n    Shown once on creation; only SHA-256 hash is stored server-side.\n  sources:\n  - openapi/roamzy-io-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/roamzy-io/authentication/roamzy-io-authentication.yml
summary_line: http · 1 scheme
tags:
- eSIM
- Telecommunications
- Travel
- IoT
- Data
---
