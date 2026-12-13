---
anonymous_access: false
api_key_in: []
api_specs:
- filename: huntress-accounts-api-openapi.yml
  format: yaml
  label: Huntress Accounts API
  slug: huntress-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-accounts-api-openapi.yml
- filename: huntress-actor-api-openapi.yml
  format: yaml
  label: Huntress Actor API
  slug: huntress-actor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-actor-api-openapi.yml
- filename: huntress-agents-api-openapi.yml
  format: yaml
  label: Huntress Agents API
  slug: huntress-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-agents-api-openapi.yml
- filename: huntress-escalations-api-openapi.yml
  format: yaml
  label: Huntress Escalations API
  slug: huntress-escalations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-escalations-api-openapi.yml
- filename: huntress-external-recon-api-openapi.yml
  format: yaml
  label: Huntress External Recon API
  slug: huntress-external-recon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-external-recon-api-openapi.yml
- filename: huntress-identities-api-openapi.yml
  format: yaml
  label: Huntress Identities API
  slug: huntress-identities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-identities-api-openapi.yml
- filename: huntress-incident-reports-api-openapi.yml
  format: yaml
  label: Huntress Incident Reports API
  slug: huntress-incident-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-incident-reports-api-openapi.yml
- filename: huntress-invoices-api-openapi.yml
  format: yaml
  label: Huntress Invoices API
  slug: huntress-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-invoices-api-openapi.yml
- filename: huntress-known-vpns-api-openapi.yml
  format: yaml
  label: Huntress Known VPNs API
  slug: huntress-known-vpns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-known-vpns-api-openapi.yml
- filename: huntress-organizations-api-openapi.yml
  format: yaml
  label: Huntress Organizations API
  slug: huntress-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-organizations-api-openapi.yml
- filename: huntress-platform-actions-api-openapi.yml
  format: yaml
  label: Huntress Platform Actions API
  slug: huntress-platform-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-platform-actions-api-openapi.yml
- filename: huntress-reseller-api-openapi.yml
  format: yaml
  label: Huntress Reseller API
  slug: huntress-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-reseller-api-openapi.yml
- filename: huntress-siem-api-openapi.yml
  format: yaml
  label: Huntress SIEM API
  slug: huntress-siem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-siem-api-openapi.yml
- filename: huntress-signals-api-openapi.yml
  format: yaml
  label: Huntress Signals API
  slug: huntress-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-signals-api-openapi.yml
- filename: huntress-summary-reports-api-openapi.yml
  format: yaml
  label: Huntress Summary Reports API
  slug: huntress-summary-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-summary-reports-api-openapi.yml
- filename: huntress-unwanted-access-rules-api-openapi.yml
  format: yaml
  label: Huntress Unwanted Access Rules API
  slug: huntress-unwanted-access-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-unwanted-access-rules-api-openapi.yml
- filename: huntress-users-api-openapi.yml
  format: yaml
  label: Huntress Users API
  slug: huntress-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-users-api-openapi.yml
- filename: huntress-pdf-reports-api-openapi.yml
  format: yaml
  label: Huntress PDF Reports API
  slug: huntress-pdf-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-pdf-reports-api-openapi.yml
- filename: huntress-posture-assessments-api-openapi.yml
  format: yaml
  label: Huntress Posture Assessments API
  slug: huntress-posture-assessments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-posture-assessments-api-openapi.yml
- filename: huntress-remote-access-api-openapi.yml
  format: yaml
  label: Huntress Remote Access API
  slug: huntress-remote-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-remote-access-api-openapi.yml
- filename: huntress-security-controls-api-openapi.yml
  format: yaml
  label: Huntress Security Controls API
  slug: huntress-security-controls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-security-controls-api-openapi.yml
- filename: huntress-trials-api-openapi.yml
  format: yaml
  label: Huntress Trials API
  slug: huntress-trials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/huntress/openapi/huntress-trials-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Huntress Authentication
name_suffix: Authentication
oauth_flows: []
overview: Huntress secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Huntress
provider_slug: huntress
scheme_count: 1
schemes:
- name: basic_auth
  scheme: basic
  sources:
  - openapi/huntress-rest-openapi.json
  type: http
slug: huntress-authentication
source_filename: huntress-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-07-19'\nmethod: derived\nsource: openapi/huntress-rest-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: basic_auth\n  type: http\n  scheme: basic\n  sources:\n  - openapi/huntress-rest-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/huntress/authentication/huntress-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Security
- Cybersecurity
- Managed Detection and Response
- Endpoint Security
- SOC
- SIEM
- Identity Threat Detection
- MSP
- Webhook
---
