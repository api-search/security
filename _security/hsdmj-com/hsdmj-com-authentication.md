---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hsdmj-com-agent-connect-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology Agent connect API
  slug: hsdmj-com-agent-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-agent-connect-api-openapi.yml
- filename: hsdmj-com-eftnix-agent-hire-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology Eftnix Agent Hire API
  slug: hsdmj-com-eftnix-agent-hire-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-eftnix-agent-hire-api-openapi.yml
- filename: hsdmj-com-system-api-openapi.yml
  format: yaml
  label: Siddiqiya Technology System API
  slug: hsdmj-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hsdmj-com/openapi/hsdmj-com-system-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Siddiqiya Technology Authentication
name_suffix: Authentication
oauth_flows: []
overview: Siddiqiya Technology secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Siddiqiya Technology
provider_slug: hsdmj-com
scheme_count: 1
schemes:
- description: An Eftnix AI API key (emk_ and 64 hex characters). Make one in the Eftnix AI developer console (/developers), or a business owner in Siddiqiya Cloud → Eftnix AI → API keys; each key has the limits its owner set, and jobs run on that workspace's Eftnix AI plan. Only a SHA-256 hash of the key is stored. Also accepted as the X-Api-Key header.
  name: ApiKey
  scheme: bearer
  sources:
  - openapi/hsdmj-com-openapi.yml
  type: http
slug: hsdmj-com-authentication
source_filename: hsdmj-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: derived\nsource: openapi/hsdmj-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: ApiKey\n  type: http\n  scheme: bearer\n  description: An Eftnix AI API key (emk_ and 64 hex characters). Make one in the Eftnix AI\n    developer console (/developers), or a business owner in Siddiqiya Cloud → Eftnix AI → API\n    keys; each key has the limits its owner set, and jobs run on that workspace's Eftnix AI\n    plan. Only a SHA-256 hash of the key is stored. Also accepted as the X-Api-Key header.\n  sources:\n  - openapi/hsdmj-com-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/hsdmj-com/authentication/hsdmj-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- A2A
- MCP
- Content Generation
- Translation
- Point-of-Sale
- Bangladesh
---
