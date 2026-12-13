---
anonymous_access: false
api_key_in: []
api_specs:
- filename: usedalea-ai-openapi-generated.yml
  format: yaml
  label: Dalea AI API
  slug: usedalea-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usedalea-ai/openapi/_ae-authored/usedalea-ai-openapi-generated.yml
auth_types: []
description: Authentication schemes for Dalea MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Dalea AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Dalea AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Dalea AI
provider_slug: usedalea-ai
scheme_count: 2
schemes:
- evidence: Clients get a token through OAuth, or send an API key when they cannot run OAuth.
  how_to_obtain: Clients get a token through OAuth, or send an API key when they cannot run OAuth.
  name: OAuth 2.1
  scopes:
  - dalea:read
  - dalea:write
  - offline_access
  type: oauth2
- evidence: 'API keys start with dalea_mcp_ and are sent as Authorization: Bearer <key> .'
  header: Authorization
  how_to_obtain: 'API keys start with dalea_mcp_ and are sent as Authorization: Bearer <key> .'
  location: header
  name: API key
  type: apiKey
slug: usedalea-ai-authentication
source_filename: usedalea-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://usedalea.ai/docs/mcp/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://usedalea.ai/docs/mcp/authentication\nsources:\n- https://usedalea.ai/docs/mcp/authentication\ndescription: Authentication schemes for Dalea MCP\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Clients get a token through OAuth, or send an API key when they cannot run OAuth.\n  scopes:\n  - dalea:read\n  - dalea:write\n  - offline_access\n  how_to_obtain: Clients get a token through OAuth, or send an API key when they cannot run OAuth.\n- type: apiKey\n  name: API key\n  evidence: 'API keys start with dalea_mcp_ and are sent as Authorization: Bearer <key> .'\n  location: header\n  header: Authorization\n  how_to_obtain: 'API keys start with dalea_mcp_ and are sent as Authorization: Bearer <key> .'\ndocs: https://usedalea.ai/docs/mcp/authentication\n"
source_yaml_url: https://artifacts.apis.io/usedalea-ai/authentication/usedalea-ai-authentication.yml
summary_line: 2 schemes
tags:
- Content Creation
- Social Media
- AI Tools
- Instagram
- TikTok
- Video Editing
- Carousel Generator
- Profile Analysis
---
