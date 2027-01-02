---
anonymous_access: false
api_key_in: []
api_specs:
- filename: topheads-ai-candidates-api-openapi.yml
  format: yaml
  label: TOPHEADS Candidates API
  slug: topheads-ai-candidates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-candidates-api-openapi.yml
- filename: topheads-ai-health-api-openapi.yml
  format: yaml
  label: TOPHEADS Health API
  slug: topheads-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-health-api-openapi.yml
- filename: topheads-ai-intro-requests-api-openapi.yml
  format: yaml
  label: TOPHEADS Intro Requests API
  slug: topheads-ai-intro-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/topheads-ai/openapi/topheads-ai-intro-requests-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TOPHEADS Authentication
name_suffix: Authentication
oauth_flows: []
overview: TOPHEADS secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: TOPHEADS
provider_slug: topheads-ai
scheme_count: 2
schemes:
- applies_to:
  - Agent REST API
  - company MCP server
  bearerFormat: API key (th_live_...)
  description: 'Issue a key from the TOPHEADS employer dashboard. Send as ''Authorization: Bearer th_live_...''.'
  key_format: th_live_<32 hex chars>
  name: bearerAuth
  rotation: If a key is lost or leaked, revoke it immediately from the dashboard and create a new one.
  scheme: bearer
  sources:
  - openapi/topheads-ai-agent-api-openapi.yml
  - https://topheads.ai/docs/agent-api#authentication
  storage: Keys are SHA-256 hashed at rest - the plaintext is shown once at creation and cannot be recovered.
  type: http
  unauthenticated:
  - GET /v1/health
  - GET /v1/openapi.json
- applies_to:
  - candidate MCP connector
  authorization_servers:
  - https://fkfyihitfywcyrxuqtlm.supabase.co/auth/v1
  description: The candidate MCP connector at https://mcp.topheads.ai/mcp signs in with a TOPHEADS account over OAuth; its protected-resource metadata names the Supabase auth server.
  name: candidateOAuth
  resource_metadata: https://mcp.topheads.ai/.well-known/oauth-protected-resource/mcp
  scopes:
  - openid
  - email
  - profile
  - offline_access
  sources:
  - https://mcp.topheads.ai/.well-known/oauth-protected-resource
  - https://topheads.ai/docs/agent-api/mcp
  type: oauth2
slug: topheads-ai-authentication
source_filename: topheads-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: openapi/topheads-ai-agent-api-openapi.yml ; https://topheads.ai/docs/agent-api#authentication ; https://mcp.topheads.ai/.well-known/oauth-protected-resource\ndocs: https://topheads.ai/docs/agent-api\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key (th_live_...)\n  description: 'Issue a key from the TOPHEADS employer dashboard. Send as ''Authorization: Bearer th_live_...''.'\n  key_format: th_live_<32 hex chars>\n  storage: Keys are SHA-256 hashed at rest - the plaintext is shown once at creation and cannot be recovered.\n  rotation: If a key is lost or leaked, revoke it immediately from the dashboard and create a new one.\n  applies_to: [Agent REST API, company MCP server]\n  unauthenticated: [GET /v1/health, GET /v1/openapi.json]\n  sources:\n  - openapi/topheads-ai-agent-api-openapi.yml\n  - https://topheads.ai/docs/agent-api#authentication\n\
  - name: candidateOAuth\n  type: oauth2\n  description: The candidate MCP connector at https://mcp.topheads.ai/mcp signs in with a TOPHEADS account over OAuth; its protected-resource metadata names the Supabase auth server.\n  authorization_servers: [https://fkfyihitfywcyrxuqtlm.supabase.co/auth/v1]\n  scopes: [openid, email, profile, offline_access]\n  resource_metadata: https://mcp.topheads.ai/.well-known/oauth-protected-resource/mcp\n  applies_to: [candidate MCP connector]\n  sources:\n  - https://mcp.topheads.ai/.well-known/oauth-protected-resource\n  - https://topheads.ai/docs/agent-api/mcp\n"
source_yaml_url: https://artifacts.apis.io/topheads-ai/authentication/topheads-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Executive Search
- Recruiting
- Talent Marketplace
- Careers
- Human Resources
- MCP
- AI Agents
---
