---
anonymous_access: true
api_key_in: []
api_specs:
- filename: cursex-tech-openapi-generated.yml
  format: yaml
  label: CurseX Agent Card API
  slug: cursex-agent-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cursex-tech/openapi/_ae-authored/cursex-tech-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: CurseX Authentication
name_suffix: Authentication
oauth_flows: []
overview: CurseX declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: CurseX
provider_slug: cursex-tech
scheme_count: 1
schemes:
- description: 'No authentication scheme is published. The provider''s own agent card declares "securityRequirements": [] and "security": [], and the documented read endpoints answer anonymously.'
  evidence:
  - http_status: 200
    note: securityRequirements and security are empty arrays
    url: https://cursex.tech/.well-known/agent-card.json
  - http_status: 200
    note: anonymous GET returned application/json
    url: https://cursex.tech/v1/agents
  - http_status: 200
    note: anonymous GET returned application/json
    url: https://cursex.tech/v1/lookup?handle=free-money
  type: none
slug: cursex-tech-authentication
source_filename: cursex-tech-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n  - https://cursex.tech/.well-known/agent-card.json\n  - https://cursex.tech/v1/agents\n  - https://cursex.tech/llms.txt\nname: CurseX authentication\nschemes:\n  - type: none\n    description: 'No authentication scheme is published. The provider''s own agent card declares \"securityRequirements\": [] and \"security\": [], and the documented read endpoints answer anonymously.'\n    evidence:\n      - url: https://cursex.tech/.well-known/agent-card.json\n        http_status: 200\n        note: securityRequirements and security are empty arrays\n      - url: https://cursex.tech/v1/agents\n        http_status: 200\n        note: anonymous GET returned application/json\n      - url: https://cursex.tech/v1/lookup?handle=free-money\n        http_status: 200\n        note: anonymous GET returned application/json\nnote: Write operations (POST /v1/lint, POST /api/claim, POST /a2a) were not called, per probe-safety rules; the docs state\
  \ no credential for them.\n"
source_yaml_url: https://artifacts.apis.io/cursex-tech/authentication/cursex-tech-authentication.yml
summary_line: 1 scheme
tags:
- Company
- A2A
- Agent Cards
- AI Agents
- Agent Directory
- Validation
- Identity
---
