---
anonymous_access: false
api_key_in: []
api_specs:
- filename: plantrip-io-openapi-generated.yml
  format: yaml
  label: Plantrip Agent API
  slug: plantrip-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plantrip-io/openapi/_ae-authored/plantrip-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Plantrip Authentication
name_suffix: Authentication
oauth_flows: []
overview: Plantrip declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Plantrip
provider_slug: plantrip-io
scheme_count: 2
schemes:
- description: Free API key (prefix pt_agent_) sent in the X-API-Key header. Keys are created after signing in at plantrip.io/developers ("Sign in (free) to create and manage your API keys").
  header: X-API-Key
  in: header
  key_prefix: pt_agent_
  name: apiKey
  type: apiKey
- description: 'The same API key may be sent as "Authorization: Bearer pt_agent_your_key_here" (Option 2 on the developers page). Not declared in the generated OpenAPI, which only carries the X-API-Key scheme.'
  name: bearer
  scheme: bearer
  type: http
slug: plantrip-io-authentication
source_filename: plantrip-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Plantrip authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://plantrip.io/developers\ndocs: https://plantrip.io/developers\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  description: 'Free API key (prefix pt_agent_) sent in the X-API-Key header. Keys are created after signing in at plantrip.io/developers (\"Sign in (free) to create and manage your API keys\").'\n  key_prefix: pt_agent_\n- name: bearer\n  type: http\n  scheme: bearer\n  description: 'The same API key may be sent as \"Authorization: Bearer pt_agent_your_key_here\" (Option 2 on the developers page). Not declared in the generated OpenAPI, which only carries the X-API-Key scheme.'\nmcp:\n  env_vars:\n  - PLANTRIP_API_KEY\n  - PLANTRIP_API_URL\n  evidence: https://raw.githubusercontent.com/klabianco/plantrip-mcp-server/main/README.md\noauth: false\nnote: Key issuance requires an interactive sign-in on plantrip.io; no OAuth or programmatic key-provisioning\
  \ endpoint is documented.\n"
source_yaml_url: https://artifacts.apis.io/plantrip-io/authentication/plantrip-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Travel
- Trip Planning
- Itineraries
- Artificial Intelligence
- AI Agents
- MCP
---
