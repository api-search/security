---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Backlinks Hub Authentication
name_suffix: Authentication
oauth_flows: []
overview: Backlinks Hub declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Backlinks Hub
provider_slug: backlinkshub-io
scheme_count: 1
schemes:
- applies_to: https://backlinkshub.io/mcp
  evidence: 'Point your MCP client at https://backlinkshub.io/mcp and pass Authorization: Bearer bhk_… for authentication.'
  header: Authorization
  issued_in: Web app, API tokens
  key_prefix: bhk_
  name: workspaceApiKey
  probe:
    status: 401
    url: https://backlinkshub.io/mcp
    www_authenticate: Bearer realm="backlinkshub"
  scheme: bearer
  scoped_to: workspaces and permissions
  shown_once: true
  type: http
slug: backlinkshub-io-authentication
source_filename: backlinkshub-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://backlinkshub.io/docs\ndocs: https://backlinkshub.io/docs\nsummary: Remote MCP access uses a workspace-scoped API key (prefix bhk_) sent as a Bearer token. Keys are created by a human in the web app, scoped to workspaces and permissions, and shown only once. Web app sign-in uses an HttpOnly session cookie.\nschemes:\n- name: workspaceApiKey\n  type: http\n  scheme: bearer\n  key_prefix: bhk_\n  header: Authorization\n  applies_to: https://backlinkshub.io/mcp\n  issued_in: Web app, API tokens\n  scoped_to: workspaces and permissions\n  shown_once: true\n  evidence: 'Point your MCP client at https://backlinkshub.io/mcp and pass Authorization: Bearer bhk_… for authentication.'\n  probe:\n    url: https://backlinkshub.io/mcp\n    status: 401\n    www_authenticate: Bearer realm=\"backlinkshub\"\noauth:\n  supported: false\n  note: No OAuth discovery documents served; /.well-known/oauth-protected-resource 404, /.well-known/oauth-authorization-server\
  \ 404.\n"
source_yaml_url: https://artifacts.apis.io/backlinkshub-io/authentication/backlinkshub-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Backlinks
- SEO
- Outreach
- MCP
- AI Agents
- Link Building
- Directories
---
