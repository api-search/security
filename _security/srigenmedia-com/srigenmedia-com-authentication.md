---
anonymous_access: false
api_key_in: []
api_specs:
- filename: srigenmedia-com-audit-api-openapi.yml
  format: yaml
  label: SriGen Media Audit API
  slug: srigenmedia-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-audit-api-openapi.yml
- filename: srigenmedia-com-auth-api-openapi.yml
  format: yaml
  label: SriGen Media Auth API
  slug: srigenmedia-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-auth-api-openapi.yml
- filename: srigenmedia-com-badge-api-openapi.yml
  format: yaml
  label: SriGen Media Badge API
  slug: srigenmedia-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-badge-api-openapi.yml
- filename: srigenmedia-com-billing-api-openapi.yml
  format: yaml
  label: SriGen Media Billing API
  slug: srigenmedia-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-billing-api-openapi.yml
- filename: srigenmedia-com-github-api-openapi.yml
  format: yaml
  label: SriGen Media GitHub API
  slug: srigenmedia-com-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-github-api-openapi.yml
- filename: srigenmedia-com-github-app-api-openapi.yml
  format: yaml
  label: SriGen Media Github App API
  slug: srigenmedia-com-github-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-github-app-api-openapi.yml
- filename: srigenmedia-com-health-api-openapi.yml
  format: yaml
  label: SriGen Media Health API
  slug: srigenmedia-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-health-api-openapi.yml
- filename: srigenmedia-com-keys-api-openapi.yml
  format: yaml
  label: SriGen Media Keys API
  slug: srigenmedia-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-keys-api-openapi.yml
- filename: srigenmedia-com-kya-api-openapi.yml
  format: yaml
  label: SriGen Media Kya API
  slug: srigenmedia-com-kya-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-kya-api-openapi.yml
- filename: srigenmedia-com-mcp-api-openapi.yml
  format: yaml
  label: SriGen Media MCP API
  slug: srigenmedia-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srigenmedia-com/openapi/srigenmedia-com-mcp-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SriGen Media Authentication
name_suffix: Authentication
oauth_flows: []
overview: SriGen Media secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SriGen Media
provider_slug: srigenmedia-com
scheme_count: 1
schemes:
- bearerFormat: craft_live_* or signed tenant token
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/craft-openapi.json
  - openapi/kavach-openapi.json
  type: http
slug: srigenmedia-com-authentication
source_filename: srigenmedia-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: derived\nsource: openapi/craft-openapi.json, openapi/kavach-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: craft_live_* or signed tenant token\n  sources:\n  - openapi/craft-openapi.json\n  - openapi/kavach-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/srigenmedia-com/authentication/srigenmedia-com-authentication.yml
summary_line: http · 1 scheme
tags:
- AI Governance
- Compliance Verification
- Sovereign Cloud
- FinTech
- Post‑Quantum Security
---
