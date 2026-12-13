---
anonymous_access: false
api_key_in:
- cookie
- header
api_specs:
- filename: reachsocial-dev-openapi.yml
  format: yaml
  label: ReachSocial API
  slug: reachsocial-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reachsocial-dev/openapi/reachsocial-dev-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 7
method: derived
name: ReachSocial Authentication
name_suffix: Authentication
oauth_flows: []
overview: ReachSocial secures its APIs with apiKey and http across 7 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ReachSocial
provider_slug: reachsocial-dev
scheme_count: 7
schemes:
- description: ReachSocial customer or internal B2B API key. Execution keys cannot administer accounts or purchases.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/reachsocial-dev-openapi.yml
  type: http
- description: x402 v2 payment signature after the initial 402 challenge.
  in: header
  name: x402Payment
  parameter: PAYMENT-SIGNATURE
  sources:
  - openapi/reachsocial-dev-openapi.yml
  type: apiKey
- description: Opaque token returned once for an anonymous asynchronous job.
  in: header
  name: jobToken
  parameter: X-Job-Token
  sources:
  - openapi/reachsocial-dev-openapi.yml
  type: apiKey
- description: Protected owner-operations token; never used by public agents.
  in: header
  name: adminToken
  parameter: X-Admin-Token
  sources:
  - openapi/reachsocial-dev-openapi.yml
  type: apiKey
- description: Verified-email browser session. Mutations also require X-CSRF-Token.
  in: cookie
  name: customerSession
  parameter: reachsocial_customer
  sources:
  - openapi/reachsocial-dev-openapi.yml
  type: apiKey
- description: Original anonymous batch recovery key. Protect it like a password; unused credit never expires.
  in: header
  name: batchCredit
  parameter: X-Batch-Credit
  sources:
  - openapi/reachsocial-dev-openapi.yml
  type: apiKey
- description: Private anonymous credit spending/recovery capability saved before payment. No signup required; keep it secret.
  in: header
  name: creditCapability
  parameter: X-Credit-Capability
  sources:
  - openapi/reachsocial-dev-openapi.yml
  type: apiKey
slug: reachsocial-dev-authentication
source_filename: reachsocial-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: derived\nsource: openapi/reachsocial-dev-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: ReachSocial customer or internal B2B API key. Execution keys cannot administer\n    accounts or purchases.\n  sources:\n  - openapi/reachsocial-dev-openapi.yml\n- name: x402Payment\n  type: apiKey\n  in: header\n  parameter: PAYMENT-SIGNATURE\n  description: x402 v2 payment signature after the initial 402 challenge.\n  sources:\n  - openapi/reachsocial-dev-openapi.yml\n- name: jobToken\n  type: apiKey\n  in: header\n  parameter: X-Job-Token\n  description: Opaque token returned once for an anonymous asynchronous job.\n  sources:\n  - openapi/reachsocial-dev-openapi.yml\n- name: adminToken\n  type: apiKey\n  in: header\n  parameter: X-Admin-Token\n  description: Protected owner-operations token; never used by public agents.\n  sources:\n\
  \  - openapi/reachsocial-dev-openapi.yml\n- name: customerSession\n  type: apiKey\n  in: cookie\n  parameter: reachsocial_customer\n  description: Verified-email browser session. Mutations also require X-CSRF-Token.\n  sources:\n  - openapi/reachsocial-dev-openapi.yml\n- name: batchCredit\n  type: apiKey\n  in: header\n  parameter: X-Batch-Credit\n  description: Original anonymous batch recovery key. Protect it like a password; unused credit\n    never expires.\n  sources:\n  - openapi/reachsocial-dev-openapi.yml\n- name: creditCapability\n  type: apiKey\n  in: header\n  parameter: X-Credit-Capability\n  description: Private anonymous credit spending/recovery capability saved before payment. No\n    signup required; keep it secret.\n  sources:\n  - openapi/reachsocial-dev-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/reachsocial-dev/authentication/reachsocial-dev-authentication.yml
summary_line: apiKey/http · 7 schemes
tags:
- Social
- Data
- Public
- Payments
- MCP
- Agents
- x402
---
