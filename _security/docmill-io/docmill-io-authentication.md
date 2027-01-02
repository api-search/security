---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Docmill Authentication
name_suffix: Authentication
oauth_flows: []
overview: Docmill declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Docmill
provider_slug: docmill-io
scheme_count: 1
schemes:
- evidence: npm @docmill/mcp-server@0.1.2 dist/client.js (authorization Bearer ${apiKey}); registry env var DOCMILL_API_KEY
  format: Bearer <DOCMILL_API_KEY>
  header: Authorization
  in: header
  name: Docmill API key
  scheme: bearer
  type: http
slug: docmill-io-authentication
source_filename: docmill-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://registry.npmjs.org/@docmill/mcp-server\nsummary: The provider's own MCP client (@docmill/mcp-server dist/client.js) calls https://api.docmill.io with an Authorization Bearer header carrying a Docmill API key, which the MCP Registry entry says is created at https://docmill.io. No public API reference could be read (docmill.io and api.docmill.io reset every TLS connection on 2026-12-25).\nschemes:\n- type: http\n  scheme: bearer\n  name: Docmill API key\n  in: header\n  header: Authorization\n  format: 'Bearer <DOCMILL_API_KEY>'\n  evidence: npm @docmill/mcp-server@0.1.2 dist/client.js (authorization Bearer ${apiKey}); registry env var DOCMILL_API_KEY\n"
source_yaml_url: https://artifacts.apis.io/docmill-io/authentication/docmill-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Document Generation
- PDF
- Templates
- MCP
- DOCX
- XLSX
---
