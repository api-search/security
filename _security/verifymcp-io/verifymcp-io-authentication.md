---
anonymous_access: false
api_key_in: []
api_specs:
- filename: verifymcp-io-change-feeds-api-openapi.yml
  format: yaml
  label: VerifyMCP Change feeds API
  slug: verifymcp-io-change-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-change-feeds-api-openapi.yml
- filename: verifymcp-io-search-api-openapi.yml
  format: yaml
  label: VerifyMCP Search API
  slug: verifymcp-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-search-api-openapi.yml
- filename: verifymcp-io-trust-reports-api-openapi.yml
  format: yaml
  label: VerifyMCP Trust reports API
  slug: verifymcp-io-trust-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifymcp-io/openapi/verifymcp-io-trust-reports-api-openapi.yml
auth_types: []
description: OAuth 2.1 authentication using RFC 9728 protected‑resource metadata with bearer tokens in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: VerifyMCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: VerifyMCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: VerifyMCP
provider_slug: verifymcp-io
scheme_count: 1
schemes:
- evidence: Bearer token your authorization server issued; on failure, point the client at the RFC 9728 metadata so it can start the OAuth flow.
  header: Authorization
  location: header
  name: Bearer
  scopes:
  - mcp:read
  - mcp:write
  type: http-bearer
slug: verifymcp-io-authentication
source_filename: verifymcp-io-authentication.yml
source_heading: Authentication Profile
source_url: https://verifymcp.io/docs/remote/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://verifymcp.io/docs/remote/authentication\nsources:\n- https://verifymcp.io/docs/remote/authentication\ndescription: OAuth 2.1 authentication using RFC 9728 protected‑resource metadata with bearer tokens in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Bearer token your authorization server issued; on failure, point the client at the RFC 9728 metadata so it can start the OAuth flow.\n  location: header\n  header: Authorization\n  scopes:\n  - mcp:read\n  - mcp:write\ndocs: https://verifymcp.io/docs/remote/authentication\n"
source_yaml_url: https://artifacts.apis.io/verifymcp-io/authentication/verifymcp-io-authentication.yml
summary_line: 1 scheme
tags:
- Security
- MCP
- Directory
- Trust Score
- Beta
---
