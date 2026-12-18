---
anonymous_access: false
api_key_in: []
api_specs:
- filename: guide-co-openapi-generated.yml
  format: yaml
  label: Guide External API
  slug: guide-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/guide-co/openapi/_ae-authored/guide-co-openapi-generated.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Guide Authentication
name_suffix: Authentication
oauth_flows: []
overview: Guide secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Guide
provider_slug: guide-co
scheme_count: 1
schemes:
- access: read-only
  description: Send the key on every request in a header named api_key . Guide shows the full key once; afterwards only the last four characters, who created it, and when. There is no option in Settings to turn a key off. A key always covers the whole account. It cannot be limited to one person or one pool.
  failure: A missing or wrong key returns 401 and "Invalid API key"
  header: api_key
  in: header
  key_revocation: '"there is no option in Settings to turn a key off" (per the docs)'
  key_rotation: not documented
  name: apiKey
  scope_granularity: account
  sources:
  - https://support.guide.co/en/articles/18302735-creating-a-guide-api-key
  - openapi/_ae-authored/guide-co-openapi-generated.yml
  type: apiKey
slug: guide-co-authentication
source_filename: guide-co-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://support.guide.co/en/articles/18302735-creating-a-guide-api-key\ndocs: https://support.guide.co/en/articles/18302735-creating-a-guide-api-key\nsummary:\n  types:\n  - apiKey\n  note: One account-scoped, read-only API key per request. Admins create keys in Settings > Integrations > Guide API keys.\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: api_key\n  description: 'Send the key on every request in a header named api_key . Guide shows the full key once; afterwards\n    only the last four characters, who created it, and when. There is no option in Settings to turn a key off.\n    A key always covers the whole account. It cannot be limited to one person or one pool.'\n  access: read-only\n  scope_granularity: account\n  key_rotation: not documented\n  key_revocation: '\"there is no option in Settings to turn a key off\" (per the docs)'\n  failure: 'A missing or wrong key returns 401 and \"Invalid API\
  \ key\"'\n  sources:\n  - https://support.guide.co/en/articles/18302735-creating-a-guide-api-key\n  - openapi/_ae-authored/guide-co-openapi-generated.yml\n"
source_yaml_url: https://artifacts.apis.io/guide-co/authentication/guide-co-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Recruiting
- Interview Scheduling
- Artificial Intelligence
- Human Resources
- Candidate Experience
- Talent Acquisition
---
