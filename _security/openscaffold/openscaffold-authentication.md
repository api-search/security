---
anonymous_access: false
api_key_in: []
api_specs:
- filename: openscaffold-openapi-generated.yml
  format: yaml
  label: OpenScaffold Custom Source API
  slug: openscaffold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openscaffold/openapi/_ae-authored/openscaffold-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OpenScaffold Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenScaffold declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: OpenScaffold
provider_slug: openscaffold
scheme_count: 2
schemes:
- applies_to: https://app.openscaffold.ai/api/mcp/mcp
  authorization_server: https://clerk.openscaffold.ai
  description: Your agent signs in as you, in the one workspace you pick, through a browser sign-in (claude mcp login osm / codex mcp login osm). No API key is copied anywhere. Only agents running on your own machine can sign in.
  evidence: Anonymous initialize returned 401 {"error":"invalid_token"} with WWW-Authenticate Bearer resource_metadata=... (probed 2026-12-09).
  flows:
  - authorization_code
  name: osm MCP OAuth
  pkce: S256
  protected_resource_metadata: https://app.openscaffold.ai/.well-known/oauth-protected-resource/api/mcp/mcp
  type: oauth2
- applies_to: https://app.openscaffold.ai/api/sources/push
  description: A workspace admin creates the token in Settings › Sources › Custom source; it is shown once. The token acts for the admin who created it and stops working if they are no longer a workspace admin. Disconnecting refuses the token at once.
  key_prefix: os_push_
  name: Custom source push token
  scheme: bearer
  type: http
slug: openscaffold-authentication
source_filename: openscaffold-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource:\n- https://docs.openscaffold.ai/coding-agents\n- https://docs.openscaffold.ai/custom-source\n- https://app.openscaffold.ai/.well-known/oauth-protected-resource/api/mcp/mcp\n- https://clerk.openscaffold.ai/.well-known/oauth-authorization-server\nname: OpenScaffold authentication\ndocs: https://docs.openscaffold.ai/coding-agents\nschemes:\n- name: osm MCP OAuth\n  type: oauth2\n  applies_to: https://app.openscaffold.ai/api/mcp/mcp\n  flows: [authorization_code]\n  pkce: S256\n  authorization_server: https://clerk.openscaffold.ai\n  protected_resource_metadata: https://app.openscaffold.ai/.well-known/oauth-protected-resource/api/mcp/mcp\n  description: Your agent signs in as you, in the one workspace you pick, through a browser sign-in (claude mcp login osm / codex mcp login osm). No API key is copied anywhere. Only agents running on your own machine can sign in.\n  evidence: 'Anonymous initialize returned 401 {\"error\":\"invalid_token\"\
  } with WWW-Authenticate Bearer resource_metadata=... (probed 2026-12-09).'\n- name: Custom source push token\n  type: http\n  scheme: bearer\n  key_prefix: os_push_\n  applies_to: https://app.openscaffold.ai/api/sources/push\n  description: A workspace admin creates the token in Settings › Sources › Custom source; it is shown once. The token acts for the admin who created it and stops working if they are no longer a workspace admin. Disconnecting refuses the token at once.\n"
source_yaml_url: https://artifacts.apis.io/openscaffold/authentication/openscaffold-authentication.yml
summary_line: 2 schemes
tags:
- Deployment
- AI Agents
- Customer Intelligence
- MCP
- Developer Tools
- Playbooks
- Integration
---
