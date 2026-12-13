---
anonymous_access: false
api_key_in: []
api_specs:
- filename: yivi-demo-issuance-api-openapi.yml
  format: yaml
  label: Yivi Demo Issuance API
  slug: yivi-demo-issuance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-demo-issuance-api-openapi.yml
- filename: yivi-environments-api-openapi.yml
  format: yaml
  label: Yivi Environments API
  slug: yivi-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-environments-api-openapi.yml
- filename: yivi-logout-api-openapi.yml
  format: yaml
  label: Yivi Logout API
  slug: yivi-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-logout-api-openapi.yml
- filename: yivi-organizations-api-openapi.yml
  format: yaml
  label: Yivi Organizations API
  slug: yivi-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-organizations-api-openapi.yml
- filename: yivi-profile-api-openapi.yml
  format: yaml
  label: Yivi Profile API
  slug: yivi-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-profile-api-openapi.yml
- filename: yivi-refreshtoken-api-openapi.yml
  format: yaml
  label: Yivi Refreshtoken API
  slug: yivi-refreshtoken-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-refreshtoken-api-openapi.yml
- filename: yivi-session-api-openapi.yml
  format: yaml
  label: Yivi Session API
  slug: yivi-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-session-api-openapi.yml
- filename: yivi-token-api-openapi.yml
  format: yaml
  label: Yivi Token API
  slug: yivi-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-token-api-openapi.yml
- filename: yivi-trust-models-api-openapi.yml
  format: yaml
  label: Yivi Trust Models API
  slug: yivi-trust-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-trust-models-api-openapi.yml
- filename: yivi-yivi-api-openapi.yml
  format: yaml
  label: Yivi Yivi API
  slug: yivi-yivi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yivi/openapi/yivi-yivi-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Yivi Authentication
name_suffix: Authentication
oauth_flows: []
overview: Yivi secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Yivi
provider_slug: yivi
scheme_count: 1
schemes:
- name: Basic
  scheme: basic
  sources:
  - openapi/yivi-openapi.yml
  type: http
slug: yivi-authentication
source_filename: yivi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/yivi-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: Basic\n  type: http\n  scheme: basic\n  sources:\n  - openapi/yivi-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/yivi/authentication/yivi-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Digital Identity
- Identity Wallet
- Privacy
- Authentication
- Verifiable Credentials
- Self-Sovereign Identity
---
