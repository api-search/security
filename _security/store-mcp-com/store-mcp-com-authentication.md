---
anonymous_access: false
api_key_in: []
api_specs:
- filename: store-mcp-com-openapi-generated.yml
  format: yaml
  label: Store MCP API
  slug: store-mcp-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/store-mcp-com/openapi/_ae-authored/store-mcp-com-openapi-generated.yml
auth_types: []
description: Authentication methods for Store MCP as described in the documentation.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Store MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Store MCP declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Store MCP
provider_slug: store-mcp-com
scheme_count: 2
schemes:
- evidence: 'Discover schemas with GET https://store-mcp.com/api/tools and an Authorization: Bearer header.'
  header: Authorization
  how_to_obtain: Sign in and create an API key in Connect AI with View only access to your chosen store.
  location: header
  name: API Key Bearer Token
  type: http-bearer
- evidence: MCP OAuth and API keys MCP clients discover OAuth authorization and request browser consent, using PKCE and supported CIMD or dynamic registration.
  header: Authorization
  how_to_obtain: Clients discover OAuth authorization and request browser consent using PKCE as described in the MCP OAuth documentation.
  location: header
  name: MCP OAuth
  type: oauth2
slug: store-mcp-com-authentication
source_filename: store-mcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://store-mcp.com/docs/quickstart
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://store-mcp.com/docs/quickstart\nsources:\n- https://store-mcp.com/docs/quickstart\n- https://store-mcp.com/docs/api\ndescription: Authentication methods for Store MCP as described in the documentation.\nschemes:\n- type: http-bearer\n  name: API Key Bearer Token\n  evidence: 'Discover schemas with GET https://store-mcp.com/api/tools and an Authorization: Bearer header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in and create an API key in Connect AI with View only access to your chosen store.\n- type: oauth2\n  name: MCP OAuth\n  evidence: MCP OAuth and API keys MCP clients discover OAuth authorization and request browser consent, using PKCE and supported CIMD or dynamic\n    registration.\n  location: header\n  header: Authorization\n  how_to_obtain: Clients discover OAuth authorization and request browser consent using PKCE as described in the\
  \ MCP OAuth documentation.\ndocs: https://store-mcp.com/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/store-mcp-com/authentication/store-mcp-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- E-Commerce
- Artificial Intelligence
- Integration
- Automation
---
