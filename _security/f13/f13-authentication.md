---
anonymous_access: false
api_key_in: []
api_specs:
- filename: f13-openapi-generated.yml
  format: yaml
  label: F13 API
  slug: f13-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/f13/openapi/_ae-authored/f13-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: F13 Authentication
name_suffix: Authentication
oauth_flows: []
overview: F13 declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: F13
provider_slug: f13
scheme_count: 1
schemes:
- applies_to: every endpoint
  format: 'Authorization: Bearer f13_sk_live_…'
  header: Authorization
  in: header
  issuance: Keys are created per workspace in the dashboard (https://app.f13.com) under Settings → API keys; usage is billed to that workspace.
  key_format: '`f13_sk_live_` followed by 43 characters of random data'
  name: bearerAuth
  revocation: Revoking a key takes effect immediately; requests with a revoked key receive 401.
  scheme: bearer
  shown_once: true
  storage: Keys are stored hashed; the dashboard keeps only a short prefix.
  test_mode: false
  type: http
slug: f13-authentication
source_filename: f13-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.f13.com/authentication\ndocs: https://docs.f13.com/authentication\nname: F13 authentication\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: \"Authorization: Bearer f13_sk_live_…\"\n  key_format: \"`f13_sk_live_` followed by 43 characters of random data\"\n  issuance: Keys are created per workspace in the dashboard (https://app.f13.com) under Settings → API keys; usage is billed to that workspace.\n  shown_once: true\n  storage: Keys are stored hashed; the dashboard keeps only a short prefix.\n  revocation: Revoking a key takes effect immediately; requests with a revoked key receive 401.\n  test_mode: false\n  applies_to: every endpoint\nnotes:\n- There is no f13_sk_test_ variant; all keys are live and all successful generations are billed.\n- Keys must be used server-side only; the docs warn against shipping keys in browser bundles, mobile apps or\
  \ public repositories.\n- No OAuth or scopes are documented.\n"
source_yaml_url: https://artifacts.apis.io/f13/authentication/f13-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Generative AI
- Vector Graphics
- SVG
- Data Visualization
- Image Generation
---
