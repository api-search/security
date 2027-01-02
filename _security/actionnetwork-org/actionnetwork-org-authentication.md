---
anonymous_access: true
api_key_in: []
api_specs:
- filename: actionnetwork-org-v2-openapi-generated.yml
  format: yaml
  label: Action Network API
  slug: action-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionnetwork-org/openapi/_ae-authored/actionnetwork-org-v2-openapi-generated.yml
- filename: actionnetwork-org-v1-openapi-generated.yml
  format: yaml
  label: Action Network API v1 (deprecated)
  slug: v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionnetwork-org/openapi/_ae-authored/actionnetwork-org-v1-openapi-generated.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Action Network Authentication
name_suffix: Authentication
oauth_flows: []
overview: Action Network secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Action Network
provider_slug: actionnetwork-org
scheme_count: 2
schemes:
- description: Per-user or per-group API key generated on the API & Sync page; API keys are a partner feature.
  header: OSDI-API-Token
  in: header
  name: OSDI-API-Token
  obtain: API keys are provided by request, and are considered a partner feature. You must be a partner to generate an API key.
  rotation: Keys can be revoked and regenerated instantly from the API & Sync page.
  type: apiKey
- description: Selected POST endpoints (record helpers on actions) accept data without an API key for JavaScript forms.
  docs: https://actionnetwork.org/docs/v2/unauthenticated-post/
  name: unauthenticated-post
  type: none
slug: actionnetwork-org-authentication
source_filename: actionnetwork-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource: https://actionnetwork.org/docs/v2/\ndocs: https://actionnetwork.org/docs/v2/\nschemes:\n- name: OSDI-API-Token\n  type: apiKey\n  in: header\n  header: OSDI-API-Token\n  description: Per-user or per-group API key generated on the API & Sync page; API keys are a partner feature.\n  obtain: API keys are provided by request, and are considered a partner feature. You must be a partner to generate an API key.\n  rotation: Keys can be revoked and regenerated instantly from the API & Sync page.\n- name: unauthenticated-post\n  type: none\n  description: Selected POST endpoints (record helpers on actions) accept data without an API key for JavaScript forms.\n  docs: https://actionnetwork.org/docs/v2/unauthenticated-post/\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/actionnetwork-org/authentication/actionnetwork-org-authentication.yml
summary_line: apiKey · header OSDI-API-Token · 2 schemes
tags:
- Company
- Organizing
- Nonprofit
- Advocacy
- Fundraising
- Email Marketing
- Petitions
- Events
- OSDI
- HAL
---
