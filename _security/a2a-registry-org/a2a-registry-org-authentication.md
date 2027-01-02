---
anonymous_access: false
api_key_in: []
api_specs:
- filename: a2a-registry-org-openapi-generated.yml
  format: yaml
  label: A2A Registry API
  slug: a2a-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a2a-registry-org/openapi/_ae-authored/a2a-registry-org-openapi-generated.yml
auth_types:
- http
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Global A2A Registry Authentication
name_suffix: Authentication
oauth_flows: []
overview: Global A2A Registry secures its APIs with http and apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Global A2A Registry
provider_slug: a2a-registry-org
scheme_count: 2
schemes:
- description: Free API token created in Console -> API Tokens (https://www.a2a-registry.org/console/tokens). Tokens are prefixed zv_.
  header: 'Authorization: Bearer zv_...'
  name: BearerAuth
  scheme: bearer
  type: http
- description: The same zv_ token may be sent as X-API-Key instead of a bearer header.
  in: header
  name: X-API-Key
  type: apiKey
slug: a2a-registry-org-authentication
source_filename: a2a-registry-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Global A2A Registry authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://www.a2a-registry.org/resources/guide/api\ndocs: https://www.a2a-registry.org/resources/guide/api\nschemes:\n- type: http\n  scheme: bearer\n  name: BearerAuth\n  header: 'Authorization: Bearer zv_...'\n  description: Free API token created in Console -> API Tokens (https://www.a2a-registry.org/console/tokens). Tokens are prefixed zv_.\n- type: apiKey\n  in: header\n  name: X-API-Key\n  description: The same zv_ token may be sent as X-API-Key instead of a bearer header.\npublic_access: Listing agents (GET /public/agents without q) and looking one up (GET /public/agents/:id, /public/agents/resolve/:packageName) are open to everyone; searching, semantic discovery, /a2a/* and account endpoints need a token.\ntoken_errors:\n- token_required\n- invalid_token\n- token_revoked\n- token_expired\nagent_card_scheme: The registry agent card declares securitySchemes BearerAuth (httpAuthSecurityScheme,\
  \ scheme Bearer).\n"
source_yaml_url: https://artifacts.apis.io/a2a-registry-org/authentication/a2a-registry-org-authentication.yml
summary_line: http/apiKey · header X-API-Key · 2 schemes
tags:
- Company
- A2A
- AI Agents
- Agent Registry
- Agent Discovery
- Directories
- Agent Cards
- Agentic Web
---
