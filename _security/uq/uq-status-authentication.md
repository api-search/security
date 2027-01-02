---
anonymous_access: true
api_key_in: []
api_specs:
- filename: uq-issues-api-openapi.yml
  format: yaml
  label: University of Queensland Issues API
  slug: uq-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uq/openapi/uq-issues-api-openapi.yml
- filename: uq-status-api-openapi.yml
  format: yaml
  label: University of Queensland Status API
  slug: uq-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/uq/openapi/uq-status-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: University of Queensland Status Authentication
name_suffix: Authentication
oauth_flows: []
overview: University of Queensland declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: University of Queensland
provider_slug: uq
scheme_count: 1
schemes:
- description: No authentication required
  required: false
  type: none
slug: uq-status-authentication
source_filename: uq-status-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "authentication: '0.1'\ngenerated: '2026-08-30'\nmethod: probed\nsource: []\nx-operator: institution\nschemes:\n  - type: none\n    required: false\n    description: No authentication required\napis:\n  - name: UQ Status API\n    base_url: https://status.its.uq.edu.au\n    schemes:\n      - type: none\n        required: false\n        description: >-\n          No authentication of any kind. All five documented endpoints returned HTTP 200 to an\n          anonymous, keyless GET on 2026-08-30 with no cookie, header or token. There is no\n          registration, no API key, no OAuth flow and no rate-limit header in the response.\n    evidence:\n      - url: https://status.its.uq.edu.au/index.json\n        status: 200\n        note: keyless GET, application/json, 86,448 bytes\n      - url: https://status.its.uq.edu.au/issues/index.json\n        status: 200\n        note: keyless GET, 36,667 bytes\n      - url: https://status.its.uq.edu.au/issues/19999/index.json\n        status:\
  \ 200\n        note: keyless GET, 360 bytes\nnotes:\n  - >-\n    Every other UQ surface reviewed in this run is the opposite of this one. api.library.uq.edu.au\n    returns HTTP 403 \"Request blocked\" from CloudFront to any outside client; data.uq.edu.au\n    301-redirects to uq.sharepoint.com behind Microsoft Entra sign-in; programs-courses.uq.edu.au\n    answers GET with HTTP 405 and x-amzn-waf-action: captcha. None of those are open surfaces and\n    none carry a published authentication scheme.\n"
source_yaml_url: https://artifacts.apis.io/uq/authentication/uq-status-authentication.yml
summary_line: 1 scheme
tags:
- University
- Higher Education
- Education
- Australia
- Group of Eight
- Research
- Institutional Repository
- Identity Federation
- Status
- Library
- Research Computing
- Open Data
---
