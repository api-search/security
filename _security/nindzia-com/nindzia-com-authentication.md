---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nindzia-com-account-api-openapi.yml
  format: yaml
  label: PulsePost Account API
  slug: nindzia-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-account-api-openapi.yml
- filename: nindzia-com-channels-api-openapi.yml
  format: yaml
  label: PulsePost Channels API
  slug: nindzia-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-channels-api-openapi.yml
- filename: nindzia-com-posts-api-openapi.yml
  format: yaml
  label: PulsePost Posts API
  slug: nindzia-com-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nindzia-com/openapi/nindzia-com-posts-api-openapi.yml
auth_types: []
description: Authentication for the PulsePost REST API (raw API key in Authorization) and the MCP server (Bearer API key or OAuth sign-in).
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PulsePost Authentication
name_suffix: Authentication
oauth_flows: []
overview: PulsePost declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PulsePost
provider_slug: nindzia-com
scheme_count: 3
schemes:
- applies_to: REST API https://nindzia.com/api/public/v1
  docs: https://nindzia.com/docs/api
  evidence: Send your API key in the Authorization header. For the REST API, send the key on its own, with no Bearer prefix.
  header: Authorization
  how_to_obtain: Find or rotate the key in PulsePost under Settings → Agents / Dev → API Key.
  location: header
  name: ApiKey (REST)
  scope: The key belongs to the whole workspace (organization), so it sees every channel in it.
  type: apiKey
- applies_to: MCP server https://nindzia.com/mcp
  evidence: Add https://nindzia.com/mcp to n8n as a custom MCP server and send your PulsePost API key as a Bearer token.
  header: Authorization
  how_to_obtain: Copy your API key from Settings → Agents / Dev → API Key → Copy.
  location: header
  name: Bearer Auth
  type: http-bearer
- applies_to: MCP server https://nindzia.com/mcp
  evidence: Sign in (OAuth), no key needed
  how_to_obtain: Click Connect / Authorize on the PulsePost sign‑in page.
  name: PulsePost OAuth
  type: oauth2
slug: nindzia-com-authentication
source_filename: nindzia-com-authentication.yml
source_heading: Authentication Profile
source_url: https://nindzia.com/docs/api
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://nindzia.com/connect/n8n\nsources:\n- https://nindzia.com/docs/api\n- https://nindzia.com/connect/n8n\n- https://nindzia.com/connect/claude\n- https://nindzia.com/connect/chatgpt\n- https://nindzia.com/connect/cursor\ndescription: Authentication for the PulsePost REST API (raw API key in Authorization)\n  and the MCP server (Bearer API key or OAuth sign-in).\nschemes:\n- type: apiKey\n  name: ApiKey (REST)\n  location: header\n  header: Authorization\n  applies_to: REST API https://nindzia.com/api/public/v1\n  evidence: Send your API key in the Authorization header. For the REST API, send\n    the key on its own, with no Bearer prefix.\n  how_to_obtain: Find or rotate the key in PulsePost under Settings → Agents / Dev\n    → API Key.\n  scope: The key belongs to the whole workspace (organization), so it sees every channel\n    in it.\n  docs: https://nindzia.com/docs/api\n\
  - type: http-bearer\n  name: Bearer Auth\n  evidence: Add https://nindzia.com/mcp to n8n as a custom MCP server and send your\n    PulsePost API key as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Copy your API key from Settings → Agents / Dev → API Key → Copy.\n  applies_to: MCP server https://nindzia.com/mcp\n- type: oauth2\n  name: PulsePost OAuth\n  evidence: Sign in (OAuth), no key needed\n  how_to_obtain: Click Connect / Authorize on the PulsePost sign‑in page.\n  applies_to: MCP server https://nindzia.com/mcp\ndocs: https://nindzia.com/docs/api\n"
source_yaml_url: https://artifacts.apis.io/nindzia-com/authentication/nindzia-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Social Media
- Scheduling
- Publishing
- Content Management
- Marketing
- MCP
- Webhook
---
