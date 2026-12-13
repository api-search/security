---
anonymous_access: false
api_key_in: []
api_specs:
- filename: seoforgpt-io-agent-tools-api-openapi.yml
  format: yaml
  label: Glim AI Agent Tools API
  slug: seoforgpt-io-agent-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-agent-tools-api-openapi.yml
- filename: seoforgpt-io-analyze-api-openapi.yml
  format: yaml
  label: Glim AI Analyze API
  slug: seoforgpt-io-analyze-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-analyze-api-openapi.yml
- filename: seoforgpt-io-content-api-openapi.yml
  format: yaml
  label: Glim AI Content API
  slug: seoforgpt-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-content-api-openapi.yml
- filename: seoforgpt-io-keys-api-openapi.yml
  format: yaml
  label: Glim AI Keys API
  slug: seoforgpt-io-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-keys-api-openapi.yml
- filename: seoforgpt-io-projects-api-openapi.yml
  format: yaml
  label: Glim AI Projects API
  slug: seoforgpt-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-projects-api-openapi.yml
- filename: seoforgpt-io-prompts-api-openapi.yml
  format: yaml
  label: Glim AI Prompts API
  slug: seoforgpt-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-prompts-api-openapi.yml
- filename: seoforgpt-io-readiness-api-openapi.yml
  format: yaml
  label: Glim AI Readiness API
  slug: seoforgpt-io-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-readiness-api-openapi.yml
- filename: seoforgpt-io-reports-api-openapi.yml
  format: yaml
  label: Glim AI Reports API
  slug: seoforgpt-io-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-reports-api-openapi.yml
- filename: seoforgpt-io-shopping-api-openapi.yml
  format: yaml
  label: Glim AI Shopping API
  slug: seoforgpt-io-shopping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seoforgpt-io/openapi/seoforgpt-io-shopping-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Glim AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Glim AI secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Glim AI
provider_slug: seoforgpt-io
scheme_count: 1
schemes:
- bearerFormat: JWT or API key
  description: 'Send `Authorization: Bearer <token>`. Use a Supabase access token, a user API key (`sgpt_...`), or an expiring workspace-scoped agency partner key (`sgpt_partner_...`). Key management routes require a user session JWT; partner-key management also requires agency ownership.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/seoforgpt-io-openapi.json
  type: http
slug: seoforgpt-io-authentication
source_filename: seoforgpt-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: derived\nsource: openapi/seoforgpt-io-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT or API key\n  description: 'Send `Authorization: Bearer <token>`. Use a Supabase access token, a user API\n    key (`sgpt_...`), or an expiring workspace-scoped agency partner key (`sgpt_partner_...`).\n    Key management routes require a user session JWT; partner-key management also requires agency\n    ownership.'\n  sources:\n  - openapi/seoforgpt-io-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/seoforgpt-io/authentication/seoforgpt-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Artificial Intelligence
- Marketing
- SEO
- Digital Agencies
- Visibility
---
