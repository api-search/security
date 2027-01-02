---
anonymous_access: false
api_key_in: []
api_specs:
- filename: disputeninja-disputes-api-openapi.yml
  format: yaml
  label: DisputeNinja Disputes API
  slug: disputeninja-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disputeninja/openapi/disputeninja-disputes-api-openapi.yml
- filename: disputeninja-files-api-openapi.yml
  format: yaml
  label: DisputeNinja Files API
  slug: disputeninja-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disputeninja/openapi/disputeninja-files-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DisputeNinja Authentication
name_suffix: Authentication
oauth_flows: []
overview: DisputeNinja secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DisputeNinja
provider_slug: disputeninja
scheme_count: 1
schemes:
- credential: API key
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  name: BearerAuth
  obtain: Log in to app.disputeninja.io, navigate to settings -> API keys, click "Generate New Key", copy the key.
  scheme: bearer
  sources:
  - openapi/disputeninja-openapi.yml
  - https://docs.disputeninja.io/api-reference/authentication
  type: http
slug: disputeninja-authentication
source_filename: disputeninja-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.disputeninja.io/api-reference/authentication\ndocs: https://docs.disputeninja.io/api-reference/authentication\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  credential: API key\n  obtain: Log in to app.disputeninja.io, navigate to settings -> API keys, click \"Generate New Key\", copy the key.\n  sources:\n  - openapi/disputeninja-openapi.yml\n  - https://docs.disputeninja.io/api-reference/authentication\nnote: The docs describe only static API keys sent as Bearer tokens; no OAuth flow or scopes are documented, so no scopes artifact is written.\n"
source_yaml_url: https://artifacts.apis.io/disputeninja/authentication/disputeninja-authentication.yml
summary_line: http · 1 scheme
tags:
- Chargebacks
- Disputes
- Payments
- Fraud Prevention
- Artificial Intelligence
- Fintech
- Company
---
