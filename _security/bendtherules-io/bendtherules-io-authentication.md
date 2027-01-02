---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: Bendtherules Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bendtherules declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Bendtherules
provider_slug: bendtherules-io
scheme_count: 1
schemes:
- evidence: https://ask262.bendtherules.in/mcp
  name: anonymous
  type: none
slug: bendtherules-io-authentication
source_filename: bendtherules-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://ask262.bendtherules.in/mcp\nsummary: The hosted MCP endpoint requires no authentication; initialize, tools/list\n  and prompts/list answered 200 anonymously. No OAuth metadata is served (/.well-known/oauth-*\n  return the inspector SPA shell).\nschemes:\n- type: none\n  name: anonymous\n  evidence: https://ask262.bendtherules.in/mcp\ndocs: https://github.com/bendtherules/ask262\n"
source_yaml_url: https://artifacts.apis.io/bendtherules-io/authentication/bendtherules-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- MCP
- ECMAScript
- JavaScript
- Specification
- Developer Tools
- AI Agents
- Open Source
---
