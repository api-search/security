---
anonymous_access: false
api_key_in: []
api_specs:
- filename: server4agent-com-openapi-generated.yml
  format: yaml
  label: Server4Agent API
  slug: server4agent-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/server4agent-com/openapi/_ae-authored/server4agent-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Server4Agent Authentication
name_suffix: Authentication
oauth_flows: []
overview: Server4Agent declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Server4Agent
provider_slug: server4agent-com
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer $SERVER4AGENT_API_KEY'
  header: Authorization
  how_to_obtain: Issue a key per agent (or share one across agents) from your dashboard. The agent sends it as a bearer token on every request.
  location: header
  name: API Key
  type: http-bearer
- evidence: An OAuth‑capable MCP host needs the URL and nothing else.
  how_to_obtain: The MCP host registers itself with Server4Agent’s authorization server (dynamic client registration) and obtains a token via the browser‑based flow.
  name: OAuth
  type: oauth2
slug: server4agent-com-authentication
source_filename: server4agent-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.server4agent.com/docs/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.server4agent.com/docs/authentication\nsources:\n- https://www.server4agent.com/docs/authentication\n- https://www.server4agent.com/docs/api\n- https://www.server4agent.com/blog/claude-auto-connect-claude-issued-auth\n- https://www.server4agent.com/integrations/claude-managed-agents\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Authorization: Bearer $SERVER4AGENT_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Issue a key per agent (or share one across agents) from your dashboard. The agent sends it as a bearer token on every request.\n- type: oauth2\n  name: OAuth\n  evidence: An OAuth‑capable MCP host needs the URL and nothing else.\n  how_to_obtain: The MCP host registers itself with Server4Agent’s authorization server (dynamic client registration) and obtains a token via\n    the browser‑based flow.\ndocs: https://www.server4agent.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/server4agent-com/authentication/server4agent-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Platform
- No-Code
- Deployment
---
