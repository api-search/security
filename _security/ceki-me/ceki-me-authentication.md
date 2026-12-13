---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ceki-me-openapi-generated.yml
  format: yaml
  label: Ceki.me API
  slug: ceki-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ceki-me/openapi/_ae-authored/ceki-me-openapi-generated.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ceki.me Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ceki.me secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Ceki.me
provider_slug: ceki-me
scheme_count: 1
schemes:
- bearerFormat: bearer
  header: 'Authorization: Bearer YOUR_TOKEN'
  name: http
  scheme: bearer
  sources:
  - openapi/ceki-me-openapi.yml
  - https://ceki.me/docs/index.html
  type: http
slug: ceki-me-authentication
source_filename: ceki-me-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: searched\nsource: https://ceki.me/docs/index.html\ndocs: https://ceki.me/docs/index.html\nsummary:\n  types:\n  - http\nschemes:\n- name: http\n  type: http\n  scheme: bearer\n  bearerFormat: bearer\n  header: 'Authorization: Bearer YOUR_TOKEN'\n  sources:\n  - openapi/ceki-me-openapi.yml\n  - https://ceki.me/docs/index.html\nflows:\n- name: User API — OTP flow\n  description: 'Request OTP: POST /api/loginrequest with {\"email\"}; submit OTP: POST /api/login with {\"email\",\"password\"}; use the returned Bearer token for all subsequent requests.'\n- name: Agent API — API key\n  description: Register the agent with POST /api/agent/register; the response includes an api_key, shown only once. Agent tokens are prefixed `ag_...` (per the @ceki/sdk README). A regenerate-key operation exists (POST /agent/regenerate-key).\nnote: Flows recorded from the documentation only; no authentication endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/ceki-me/authentication/ceki-me-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Productivity
- Marketplace
- Collaboration
- Time Tracking
---
