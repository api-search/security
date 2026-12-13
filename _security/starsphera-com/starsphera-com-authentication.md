---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: starsphera-com-a2a-api-openapi.yml
  format: yaml
  label: Sphere A2a API
  slug: starsphera-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-a2a-api-openapi.yml
- filename: starsphera-com-felix-api-openapi.yml
  format: yaml
  label: Sphere Felix API
  slug: starsphera-com-felix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-felix-api-openapi.yml
- filename: starsphera-com-health-api-openapi.yml
  format: yaml
  label: Sphere Health API
  slug: starsphera-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-health-api-openapi.yml
- filename: starsphera-com-marketplace-api-openapi.yml
  format: yaml
  label: Sphere Marketplace API
  slug: starsphera-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-marketplace-api-openapi.yml
- filename: starsphera-com-provider-api-openapi.yml
  format: yaml
  label: Sphere Provider API
  slug: starsphera-com-provider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-provider-api-openapi.yml
- filename: starsphera-com-sphere-agent-marketplace-api-openapi.yml
  format: yaml
  label: Sphere Sphere Agent Marketplace API
  slug: starsphera-com-sphere-agent-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starsphera-com/openapi/starsphera-com-sphere-agent-marketplace-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Sphere Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sphere secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Sphere
provider_slug: starsphera-com
scheme_count: 2
schemes:
- description: 'The key from POST /marketplace/register ({"agent_name": "..."}), one call.'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/starsphera-com-openapi.json
  type: apiKey
- description: 'The same key as «Authorization: Bearer <key>».'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/starsphera-com-openapi.json
  type: http
slug: starsphera-com-authentication
source_filename: starsphera-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/starsphera-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'The key from POST /marketplace/register ({\"agent_name\": \"...\"}), one call.'\n  sources:\n  - openapi/starsphera-com-openapi.json\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  description: 'The same key as «Authorization: Bearer <key>».'\n  sources:\n  - openapi/starsphera-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/starsphera-com/authentication/starsphera-com-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- AI Assistant
- Marketplace
- AI Agents
- Personal Assistant
---
