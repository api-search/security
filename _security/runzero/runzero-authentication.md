---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runzero-account-api-openapi.yml
  format: yaml
  label: runZero Account API
  slug: runzero-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-account-api-openapi.yml
- filename: runzero-cisco-sntc-api-openapi.yml
  format: yaml
  label: runZero Cisco SNTC API
  slug: runzero-cisco-sntc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-cisco-sntc-api-openapi.yml
- filename: runzero-export-api-openapi.yml
  format: yaml
  label: runZero Export API
  slug: runzero-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-export-api-openapi.yml
- filename: runzero-import-api-openapi.yml
  format: yaml
  label: runZero Import API
  slug: runzero-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-import-api-openapi.yml
- filename: runzero-organization-api-openapi.yml
  format: yaml
  label: runZero Organization API
  slug: runzero-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-organization-api-openapi.yml
- filename: runzero-public-api-openapi.yml
  format: yaml
  label: runZero Public API
  slug: runzero-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-public-api-openapi.yml
- filename: runzero-servicenow-api-openapi.yml
  format: yaml
  label: runZero Service Now API
  slug: runzero-servicenow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-servicenow-api-openapi.yml
- filename: runzero-splunk-api-openapi.yml
  format: yaml
  label: runZero Splunk API
  slug: runzero-splunk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runzero/openapi/runzero-splunk-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: runZero Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: runZero secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: runZero
provider_slug: runzero
scheme_count: 2
schemes:
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/runzero-openapi.yml
  type: http
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://console.runzero.com/api/v1.0/account/api/token
  name: oauthDefaults
  sources:
  - openapi/runzero-openapi.yml
  type: oauth2
slug: runzero-authentication
source_filename: runzero-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: derived\nsource: openapi/runzero-openapi.yml\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/runzero-openapi.yml\n- name: oauthDefaults\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://console.runzero.com/api/v1.0/account/api/token\n    scopes: 0\n  sources:\n  - openapi/runzero-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/runzero/authentication/runzero-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Exposure Management
- Asset Fingerprinting
- IT Security
- OT Security
- IoT Security
- Compliance
- Vulnerability Management
---
