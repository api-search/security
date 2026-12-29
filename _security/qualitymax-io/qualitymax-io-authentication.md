---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qualitymax-io-postman-collection.json
  format: json
  label: QualityMax REST API
  slug: qualitymax-rest-api
  spec_type: Postman
  url: https://artifacts.apis.io/qualitymax-io/openapi/_original/qualitymax-io-postman-collection.json
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: QualityMax Authentication
name_suffix: Authentication
oauth_flows: []
overview: QualityMax declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QualityMax
provider_slug: qualitymax-io
scheme_count: 2
schemes:
- applies_to:
  - REST API
  - MCP server (static-token fallback)
  docs: https://docs.qualitymax.io/reference.md
  name: apiToken
  obtain: Sign in to QualityMax and create a token under Settings → API Tokens.
  scheme: bearer
  type: http
- applies_to:
  - MCP server
  docs: https://docs.qualitymax.io/quickstart-mcp.md
  name: mcpOAuth
  note: Browser OAuth handled by the MCP client (e.g. Claude Code, Smithery); no token is copied. Protected-resource metadata names app.qualitymax.io as the authorization server.
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
slug: qualitymax-io-authentication
source_filename: qualitymax-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://docs.qualitymax.io/reference.md\ndocs: https://docs.qualitymax.io/quickstart-mcp.md\nsummary: The REST API uses a bearer token created under Settings → API Tokens in the web app. The hosted MCP server at https://app.qualitymax.io/api/mcp/ uses OAuth (scopes mcp:read mcp:write) for clients that support hosted MCP OAuth, with the same static API token sent as an Authorization Bearer header as a fallback.\nschemes:\n- name: apiToken\n  type: http\n  scheme: bearer\n  applies_to: [REST API, MCP server (static-token fallback)]\n  obtain: Sign in to QualityMax and create a token under Settings → API Tokens.\n  docs: https://docs.qualitymax.io/reference.md\n- name: mcpOAuth\n  type: oauth2\n  applies_to: [MCP server]\n  scopes: ['mcp:read', 'mcp:write']\n  note: Browser OAuth handled by the MCP client (e.g. Claude Code, Smithery); no token is copied. Protected-resource metadata names app.qualitymax.io as the authorization\
  \ server.\n  docs: https://docs.qualitymax.io/quickstart-mcp.md\n"
source_yaml_url: https://artifacts.apis.io/qualitymax-io/authentication/qualitymax-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Test Automation
- Playwright
- AI
- Quality Assurance
- Code Review
- MCP
- Developer Tools
---
