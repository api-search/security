---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Eternal Dream Authentication
name_suffix: Authentication
oauth_flows: []
overview: Eternal Dream declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Eternal Dream
provider_slug: eternaldream-io
scheme_count: 1
schemes:
- applies_to: https://eternaldream.io/api/mcp
  authorization_servers:
  - https://clerk.eternaldream.io
  bearer_methods:
  - header
  evidence: 'RFC 9728 protected-resource document (HTTP 200): resource https://eternaldream.io/api/mcp, authorization_servers ["https://clerk.eternaldream.io"], scopes_supported ["email","profile"], bearer_methods_supported ["header"].'
  name: oauth2-bearer
  scopes:
  - email
  - profile
  type: oauth2
slug: eternaldream-io-authentication
source_filename: eternaldream-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: https://eternaldream.io/.well-known/oauth-protected-resource\nname: Eternal Dream authentication\ndocs: https://eternaldream.io/how-we-work\nschemes:\n- name: oauth2-bearer\n  type: oauth2\n  bearer_methods: [header]\n  authorization_servers:\n  - https://clerk.eternaldream.io\n  scopes: [email, profile]\n  applies_to: https://eternaldream.io/api/mcp\n  evidence: 'RFC 9728 protected-resource document (HTTP 200): resource https://eternaldream.io/api/mcp, authorization_servers [\"https://clerk.eternaldream.io\"], scopes_supported [\"email\",\"profile\"], bearer_methods_supported [\"header\"].'\nanonymous_access:\n  evidence: initialize and tools/list on https://eternaldream.io/api/mcp answered without credentials on 2026-12-25 (examples/). The eternaldream_get_request_status tool description says it \"Requires the account that created the request to be linked.\"\nnote: No API documentation page describes authentication; the profile\
  \ is read from the protected-resource document and the MCP tool descriptions only. clerk.eternaldream.io was not called (authorization server; probe-safety rules).\n"
source_yaml_url: https://artifacts.apis.io/eternaldream-io/authentication/eternaldream-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Funeral Services
- Marketplace
- Death Care
- Funeral Planning
- Cremation
- MCP
---
