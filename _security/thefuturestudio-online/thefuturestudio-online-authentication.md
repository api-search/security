---
anonymous_access: true
api_key_in: []
api_specs:
- filename: thefuturestudio-online-public-site-context-api-openapi.yml
  format: yaml
  label: The Future Studio Public site context API
  slug: thefuturestudio-online-public-site-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefuturestudio-online/openapi/thefuturestudio-online-public-site-context-api-openapi.yml
- filename: thefuturestudio-online-search-for-agents-api-openapi.yml
  format: yaml
  label: The Future Studio Search for Agents API
  slug: thefuturestudio-online-search-for-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/thefuturestudio-online/openapi/thefuturestudio-online-search-for-agents-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: The Future Studio Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Future Studio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: The Future Studio
provider_slug: thefuturestudio-online
scheme_count: 1
schemes:
- applies_to:
  - /api/v1/site-context
  - /.well-known/search
  - /mcp
  - /a2a
  evidence: '"They require **no authentication, no OAuth bearer token, no API key, and no agent registration**." (auth.md)'
  name: public-read-only
  type: none
slug: thefuturestudio-online-authentication
source_filename: thefuturestudio-online-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://thefuturestudio.online/auth.md\ndocs: https://thefuturestudio.online/auth.md\nsummary: All public endpoints (site-context API, Search for Agents, MCP server, A2A agent, discovery manifests) are public and read-only and require no authentication, OAuth token, API key or agent registration. The OpenAPI declares no securitySchemes. Private client surfaces are provisioned per client after human approval and are not public APIs.\nschemes:\n  - type: none\n    name: public-read-only\n    applies_to: [/api/v1/site-context, /.well-known/search, /mcp, /a2a]\n    evidence: '\"They require **no authentication, no OAuth bearer token, no API key, and no agent registration**.\" (auth.md)'\noauth:\n  authorization_server: none published\n  note: auth.md states no public /.well-known/oauth-authorization-server or /.well-known/oauth-protected-resource is published; both returned 404 on 2026-12-24.\n"
source_yaml_url: https://artifacts.apis.io/thefuturestudio-online/authentication/thefuturestudio-online-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Automation
- WhatsApp Automation
- Voice Agents
- SEO
- MCP
- A2A
- Panama
---
