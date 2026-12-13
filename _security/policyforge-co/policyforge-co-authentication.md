---
anonymous_access: false
api_key_in: []
api_specs:
- filename: policyforge-co-consent-api-openapi.yml
  format: yaml
  label: PolicyForge Consent API
  slug: policyforge-co-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/policyforge-co/openapi/policyforge-co-consent-api-openapi.yml
- filename: policyforge-co-policies-api-openapi.yml
  format: yaml
  label: PolicyForge Policies API
  slug: policyforge-co-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/policyforge-co/openapi/policyforge-co-policies-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: PolicyForge Authentication
name_suffix: Authentication
oauth_flows: []
overview: PolicyForge secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: PolicyForge
provider_slug: policyforge-co
scheme_count: 1
schemes:
- description: 'API key from your PolicyForge dashboard. Keys are prefixed with `pf_`. Example: `pf_abc123def456...`'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/policyforge-co-openapi.json
  type: http
slug: policyforge-co-authentication
source_filename: policyforge-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: derived\nsource: openapi/policyforge-co-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key from your PolicyForge dashboard. Keys are prefixed with `pf_`. Example:\n    `pf_abc123def456...`'\n  sources:\n  - openapi/policyforge-co-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/policyforge-co/authentication/policyforge-co-authentication.yml
summary_line: http · 1 scheme
tags:
- Privacy
- Artificial Intelligence
- Software-as-a-Service
- Compliance
- GDPR
- CCPA
---
