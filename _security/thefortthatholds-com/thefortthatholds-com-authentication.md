---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: The Fort That Holds Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Fort That Holds declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: The Fort That Holds
provider_slug: thefortthatholds-com
scheme_count: 3
schemes:
- evidence: https://a2a.thefortthatholds.com/.well-known/agent-card.json
  note: Agent card carries no security or securitySchemes; capabilities.extendedAgentCard is false.
  surface: River — Fort Embassy (A2A)
  type: none
- dynamic_client_registration: true
  evidence: https://github.com/TheFortThatHolds/mail
  flows:
  - authorizationCode
  pkce: true
  surface: Fortmail /mcp (self-hosted)
  type: oauth2
- evidence: https://github.com/TheFortThatHolds/mail
  in: query
  name: key
  note: 'README: "The admin key (any long random string — this gates every admin endpoint)" set with `npx wrangler secret put TRIGGER_KEY`.'
  surface: Fortmail admin endpoints (self-hosted)
  type: apiKey
slug: thefortthatholds-com-authentication
source_filename: thefortthatholds-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://a2a.thefortthatholds.com/.well-known/agent-card.json\nsummary: The River A2A embassy is anonymous (the agent card declares no securitySchemes). The self-hosted Fortmail worker gates its MCP server with OAuth (dynamic client registration + PKCE) and its admin HTTP endpoints with a deployer-chosen TRIGGER_KEY passed as a `key` query parameter.\ndocs: https://github.com/TheFortThatHolds/mail\nschemes:\n- surface: River — Fort Embassy (A2A)\n  type: none\n  evidence: https://a2a.thefortthatholds.com/.well-known/agent-card.json\n  note: Agent card carries no security or securitySchemes; capabilities.extendedAgentCard is false.\n- surface: Fortmail /mcp (self-hosted)\n  type: oauth2\n  flows: [authorizationCode]\n  pkce: true\n  dynamic_client_registration: true\n  evidence: https://github.com/TheFortThatHolds/mail\n- surface: Fortmail admin endpoints (self-hosted)\n  type: apiKey\n  in: query\n  name: key\n  evidence: https://github.com/TheFortThatHolds/mail\n\
  \  note: 'README: \"The admin key (any long random string — this gates every admin endpoint)\" set with `npx wrangler secret put TRIGGER_KEY`.'\n"
source_yaml_url: https://artifacts.apis.io/thefortthatholds-com/authentication/thefortthatholds-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- A2A
- AI Agents
- MCP
- Email
- Personal AI
- Open Source
---
