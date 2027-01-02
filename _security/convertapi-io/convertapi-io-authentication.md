---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: ConvertAPI MCP Server Authentication
name_suffix: Authentication
oauth_flows: []
overview: ConvertAPI MCP Server declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: ConvertAPI MCP Server
provider_slug: convertapi-io
scheme_count: 3
schemes:
- authorization_servers:
  - https://www.convertapi.com
  bearer_methods:
  - header
  evidence: https://mcp.convertapi.io/.well-known/oauth-protected-resource
  name: mcp-oauth
  scopes:
  - api_token.read
  surface: https://mcp.convertapi.io
  type: oauth2
- description: API Token, created at https://www.convertapi.com/a/authentication; supports Production/Development environment separation and usage limits. Used by the self-hosted MCP server via CONVERTAPI_TOKEN.
  evidence: https://www.convertapi.com/llms.txt
  name: token
  scheme: bearer
  type: http
- bearerFormat: JWT
  description: Time-limited, IP-restrictable JWT generated via POST https://v2.convertapi.com/token/jwt or self-signed with HS256 using the API Token secret.
  evidence: https://www.convertapi.com/llms.txt
  name: jwt
  scheme: bearer
  type: http
slug: convertapi-io-authentication
source_filename: convertapi-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://mcp.convertapi.io/.well-known/oauth-protected-resource\n- https://www.convertapi.com/docs/authentication\n- https://www.convertapi.com/llms.txt\ndocs: https://www.convertapi.com/docs/authentication\nsummary: 'Hosted MCP uses OAuth 2.0 bearer tokens issued by www.convertapi.com (RFC 9728 protected-resource metadata). The\n  underlying REST API and the self-hosted MCP server use an API Token, or a JWT, sent as Authorization: Bearer.'\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  surface: https://mcp.convertapi.io\n  authorization_servers:\n  - https://www.convertapi.com\n  scopes:\n  - api_token.read\n  bearer_methods:\n  - header\n  evidence: https://mcp.convertapi.io/.well-known/oauth-protected-resource\n- name: token\n  type: http\n  scheme: bearer\n  description: API Token, created at https://www.convertapi.com/a/authentication; supports Production/Development environment\n    separation and usage limits. Used\
  \ by the self-hosted MCP server via CONVERTAPI_TOKEN.\n  evidence: https://www.convertapi.com/llms.txt\n- name: jwt\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Time-limited, IP-restrictable JWT generated via POST https://v2.convertapi.com/token/jwt or self-signed with\n    HS256 using the API Token secret.\n  evidence: https://www.convertapi.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/convertapi-io/authentication/convertapi-io-authentication.yml
summary_line: 3 schemes
tags:
- MCP
- AI Agents
- File Conversion
- PDF
- Documents
- OCR
---
