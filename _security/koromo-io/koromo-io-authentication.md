---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 8
method: searched
name: koromo Authentication
name_suffix: Authentication
oauth_flows: []
overview: koromo declares 8 security scheme(s) across its OpenAPI definitions.
provider_name: koromo
provider_slug: koromo-io
scheme_count: 8
schemes:
- applies_to: https://rond.koromo.io/api
  description: 'API keys are issued per key with a capability (read-only or write) and a target calendar; the key is shown only once at issue time. Sent as "Authorization: Bearer rondo_…". Available on the Personal plan and above.'
  evidence: 'curl "https://rond.koromo.io/api/events?from=...&to=..." -H "Authorization: Bearer rondo_…"'
  key_prefix: rondo_
  name: rondo API key
  scheme: bearer
  type: http
- applies_to: https://rond.koromo.io/mcp
  authorization_servers:
  - https://rond.koromo.io
  description: MCP clients register the URL and sign in through the browser to authorize; the user chooses read-only vs create/change and which calendars (Free is read-only; Personal and above can create/change).
  name: rondo MCP OAuth
  type: oauth2
- applies_to: https://terasu.koromo.io/api/mcp
  authorization_servers:
  - https://terasu.koromo.io
  name: Terasu MCP OAuth
  scopes_ref: scopes/koromo-io-scopes.yml
  type: oauth2
- applies_to: https://workline.koromo.io/mcp
  authorization_servers:
  - https://workline.koromo.io
  docs: https://workline.koromo.io/help/connect-claude-chatgpt
  name: Workline MCP OAuth
  type: oauth2
- applies_to: https://musubi.koromo.io/mcp
  authorization_servers:
  - https://musubi.koromo.io
  name: musubi MCP OAuth
  type: oauth2
- applies_to: https://nobori.koromo.io/api/mcp
  authorization_servers:
  - https://nobori.koromo.io/api/auth
  name: Nobori MCP OAuth
  type: oauth2
- applies_to: https://tally.koromo.io/api/mcp
  authorization_servers:
  - https://tally.koromo.io/api/auth
  name: Tally MCP OAuth
  type: oauth2
- description: Outbound webhooks are signed; the header carries a timestamp and a v1 signature (e.g. "t=1793486400,v1=5f2c…").
  header: X-Rondo-Signature
  name: rondo webhook signature
  type: signature
slug: koromo-io-authentication
source_filename: koromo-io-authentication.yml
source_heading: Authentication Profile
source_url: https://rond.koromo.io/site/developers.html
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://rond.koromo.io/site/developers.html\ndocs: https://rond.koromo.io/site/developers.html\nsources:\n- https://rond.koromo.io/site/developers.html\n- https://rond.koromo.io/site/ai.html\n- https://rond.koromo.io/.well-known/oauth-protected-resource\n- https://terasu.koromo.io/.well-known/oauth-protected-resource\n- https://workline.koromo.io/.well-known/oauth-protected-resource\n- https://musubi.koromo.io/.well-known/oauth-protected-resource\n- https://nobori.koromo.io/.well-known/oauth-protected-resource\n- https://tally.koromo.io/.well-known/oauth-protected-resource\nnote: No OpenAPI is published for any koromo product. Schemes below are read from the rondo developer page and from the RFC 9728 protected-resource documents each product's MCP endpoint advertises (all fetched with GET, HTTP 200). No auth/token endpoints were called.\nschemes:\n- name: rondo API key\n  type: http\n  scheme: bearer\n  applies_to: https://rond.koromo.io/api\n\
  \  description: 'API keys are issued per key with a capability (read-only or write) and a target calendar; the key is shown only once at issue time. Sent as \"Authorization: Bearer rondo_…\". Available on the Personal plan and above.'\n  key_prefix: rondo_\n  evidence: 'curl \"https://rond.koromo.io/api/events?from=...&to=...\" -H \"Authorization: Bearer rondo_…\"'\n- name: rondo MCP OAuth\n  type: oauth2\n  applies_to: https://rond.koromo.io/mcp\n  authorization_servers: [https://rond.koromo.io]\n  description: MCP clients register the URL and sign in through the browser to authorize; the user chooses read-only vs create/change and which calendars (Free is read-only; Personal and above can create/change).\n- name: Terasu MCP OAuth\n  type: oauth2\n  applies_to: https://terasu.koromo.io/api/mcp\n  authorization_servers: [https://terasu.koromo.io]\n  scopes_ref: scopes/koromo-io-scopes.yml\n- name: Workline MCP OAuth\n  type: oauth2\n  applies_to: https://workline.koromo.io/mcp\n  authorization_servers:\
  \ [https://workline.koromo.io]\n  docs: https://workline.koromo.io/help/connect-claude-chatgpt\n- name: musubi MCP OAuth\n  type: oauth2\n  applies_to: https://musubi.koromo.io/mcp\n  authorization_servers: [https://musubi.koromo.io]\n- name: Nobori MCP OAuth\n  type: oauth2\n  applies_to: https://nobori.koromo.io/api/mcp\n  authorization_servers: [https://nobori.koromo.io/api/auth]\n- name: Tally MCP OAuth\n  type: oauth2\n  applies_to: https://tally.koromo.io/api/mcp\n  authorization_servers: [https://tally.koromo.io/api/auth]\n- name: rondo webhook signature\n  type: signature\n  header: X-Rondo-Signature\n  description: Outbound webhooks are signed; the header carries a timestamp and a v1 signature (e.g. \"t=1793486400,v1=5f2c…\").\n"
source_yaml_url: https://artifacts.apis.io/koromo-io/authentication/koromo-io-authentication.yml
summary_line: 8 schemes
tags:
- Company
- Artificial Intelligence
- Software Development
- Consulting
- CRM
- MCP
- Software-as-a-Service
- Japan
---
