---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: shasta-health-eligibility-api-openapi.yml
  format: yaml
  label: Shasta Health Eligibility API
  slug: shasta-health-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shasta-health/openapi/shasta-health-eligibility-api-openapi.yml
- filename: shasta-health-leads-api-openapi.yml
  format: yaml
  label: Shasta Health Leads API
  slug: shasta-health-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shasta-health/openapi/shasta-health-leads-api-openapi.yml
- filename: shasta-health-webhooks-api-openapi.yml
  format: yaml
  label: Shasta Health Webhooks API
  slug: shasta-health-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shasta-health/openapi/shasta-health-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Shasta Health Authentication
name_suffix: Authentication
oauth_flows: []
overview: Shasta Health secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Shasta Health
provider_slug: shasta-health
scheme_count: 1
schemes:
- description: 'Pass your API key as `Key <your-api-key>`. Example: `Authorization: Key sk_abc123`'
  env_var_suggested: SHASTA_HEALTH_API_KEY
  format: 'Authorization: Key <your-api-key>'
  in: header
  issuance: Keys are created in the Shasta provider portal under Settings > API (app.shasta.health/provider/settings/api) via "Create API Key"; the key is shown only once at creation.
  name: ApiKeyAuth
  parameter: Authorization
  rotation: Docs advise rotating keys periodically and revoking unused keys; a lost key must be replaced by generating a new one.
  sources:
  - openapi/shasta-health-openapi.yml
  - https://docs.shasta.health/guides/api/authentication
  type: apiKey
slug: shasta-health-authentication
source_filename: shasta-health-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.shasta.health/guides/api/authentication\ndocs: https://docs.shasta.health/guides/api/authentication\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: 'Authorization: Key <your-api-key>'\n  description: 'Pass your API key as `Key <your-api-key>`. Example: `Authorization: Key sk_abc123`'\n  issuance: Keys are created in the Shasta provider portal under Settings > API (app.shasta.health/provider/settings/api) via \"Create API Key\"; the key is shown only once at creation.\n  env_var_suggested: SHASTA_HEALTH_API_KEY\n  rotation: Docs advise rotating keys periodically and revoking unused keys; a lost key must be replaced by generating a new one.\n  sources:\n  - openapi/shasta-health-openapi.yml\n  - https://docs.shasta.health/guides/api/authentication\nerrors:\n- status: 401\n  code: UnauthorizedException\n \
  \ message: Unauthorized\n  when: API key missing or invalid\n- status: 403\n  code: AccessDeniedException\n  message: Site is not configured for eligibility checks\n  when: key valid but lacks permission for the requested operation\nwebhook_signing:\n  scheme: HMAC-SHA256 hex digest\n  headers: [X-Webhook-Timestamp, X-Webhook-Signature]\n  secret: Signing secret generated or entered in Settings > API > Webhooks; can be viewed or rolled there.\n  replay_guidance: Docs advise checking X-Webhook-Timestamp is within a reasonable window (e.g. 5 minutes).\n  docs: https://docs.shasta.health/guides/api/eligibility-check\noauth: none documented\n"
source_yaml_url: https://artifacts.apis.io/shasta-health/authentication/shasta-health-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Healthcare
- AI Agents
- Patient Access
- Insurance Eligibility
- Prior Authorization
- Physical Therapy
- Y Combinator
---
