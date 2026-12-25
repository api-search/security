---
anonymous_access: false
api_key_in:
- header
- query
api_specs:
- filename: foglift-io-ai-visibility-api-openapi.yml
  format: yaml
  label: Foglift AI Visibility API
  slug: foglift-io-ai-visibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foglift-io/openapi/foglift-io-ai-visibility-api-openapi.yml
- filename: foglift-io-prompts-api-openapi.yml
  format: yaml
  label: Foglift Prompts API
  slug: foglift-io-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foglift-io/openapi/foglift-io-prompts-api-openapi.yml
- filename: foglift-io-sensor-api-openapi.yml
  format: yaml
  label: Foglift Sensor API
  slug: foglift-io-sensor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foglift-io/openapi/foglift-io-sensor-api-openapi.yml
- filename: foglift-io-technical-audit-api-openapi.yml
  format: yaml
  label: Foglift Technical Audit API
  slug: foglift-io-technical-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foglift-io/openapi/foglift-io-technical-audit-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Foglift Authentication
name_suffix: Authentication
oauth_flows: []
overview: Foglift secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Foglift
provider_slug: foglift-io
scheme_count: 3
schemes:
- description: Foglift API key beginning with sk_fog_.
  in: header
  name: apiKey
  parameter: X-API-Key
  sources:
  - openapi/foglift-io-openapi.yml
  type: apiKey
- bearerFormat: sk_fog_…
  description: Foglift API key in the Authorization header.
  name: bearerApiKey
  scheme: bearer
  sources:
  - openapi/foglift-io-openapi.yml
  type: http
- description: Workspace-bound public Sensor token. JSON-body brand_id is also accepted when hostname and timestamp validation succeeds.
  in: query
  name: sensorPublicToken
  parameter: brand_id
  sources:
  - openapi/foglift-io-openapi.yml
  type: apiKey
slug: foglift-io-authentication
source_filename: foglift-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- openapi/foglift-io-openapi.yml\n- https://foglift.io/docs\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  - query\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: Foglift API key beginning with sk_fog_.\n  sources:\n  - openapi/foglift-io-openapi.yml\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  bearerFormat: sk_fog_…\n  description: Foglift API key in the Authorization header.\n  sources:\n  - openapi/foglift-io-openapi.yml\n- name: sensorPublicToken\n  type: apiKey\n  in: query\n  parameter: brand_id\n  description: Workspace-bound public Sensor token. JSON-body brand_id is also accepted when hostname\n    and timestamp validation succeeds.\n  sources:\n  - openapi/foglift-io-openapi.yml\ndocs: https://foglift.io/docs\nnotes:\n- 'Authentication is operation-specific. Most endpoints use X-API-Key; batch audit, Search Trace and analytics\n\
  \  reads also accept Authorization: Bearer <key>; sitemap audit is Bearer-only.'\n- Keys look like sk_fog_…, are generated and rotated at Dashboard → Developer, hashed with SHA-256 server-side\n  and shown only once.\n- One API key is scoped to one account; pass brand_id for multi-brand accounts.\n- GET /api/v1/scan is public (no key).\n- 'Hosted MCP server accepts browser OAuth (ChatGPT/Claude connectors) or an Authorization: Bearer sk_fog_\n  header.'\n"
source_yaml_url: https://artifacts.apis.io/foglift-io/authentication/foglift-io-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- AI Search Visibility
- Generative Engine Optimization
- Answer Engine Optimization
- SEO
- Brand Monitoring
- Google Search Console
- MCP
---
