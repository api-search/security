---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: prompeteer-ai-ai-visibility-api-openapi.yml
  format: yaml
  label: Mantar Ai Visibility API
  slug: prompeteer-ai-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-ai-visibility-api-openapi.yml
- filename: prompeteer-ai-beacon-site-check-api-openapi.yml
  format: yaml
  label: Mantar Beacon Site check API
  slug: prompeteer-ai-beacon-site-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-beacon-site-check-api-openapi.yml
- filename: prompeteer-ai-enhance-api-openapi.yml
  format: yaml
  label: Mantar Enhance API
  slug: prompeteer-ai-enhance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-enhance-api-openapi.yml
- filename: prompeteer-ai-generate-api-openapi.yml
  format: yaml
  label: Mantar Generate API
  slug: prompeteer-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-generate-api-openapi.yml
- filename: prompeteer-ai-health-api-openapi.yml
  format: yaml
  label: Mantar Health API
  slug: prompeteer-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-health-api-openapi.yml
- filename: prompeteer-ai-score-api-openapi.yml
  format: yaml
  label: Mantar Score API
  slug: prompeteer-ai-score-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-score-api-openapi.yml
- filename: prompeteer-ai-plants-api-openapi.yml
  format: yaml
  label: Mantar Plants API
  slug: prompeteer-ai-plants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prompeteer-ai/openapi/prompeteer-ai-plants-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Mantar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mantar secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Mantar
provider_slug: prompeteer-ai
scheme_count: 2
schemes:
- description: Signed-in Beacon workspace session.
  in: cookie
  name: BeaconSession
  parameter: connect.sid
  sources:
  - openapi/prompeteer-ai-openapi.yml
  type: apiKey
- description: 'API key from Settings → Integrations (format: pk_live_...)'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/prompeteer-ai-openapi.yml
  type: http
slug: prompeteer-ai-authentication
source_filename: prompeteer-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/prompeteer-ai-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: BeaconSession\n  type: apiKey\n  in: cookie\n  parameter: connect.sid\n  description: Signed-in Beacon workspace session.\n  sources:\n  - openapi/prompeteer-ai-openapi.yml\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'API key from Settings → Integrations (format: pk_live_...)'\n  sources:\n  - openapi/prompeteer-ai-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/prompeteer-ai/authentication/prompeteer-ai-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Artificial Intelligence
- Software-as-a-Service
- Productivity
- Automation
- Business
---
