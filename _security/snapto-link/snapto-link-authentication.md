---
anonymous_access: false
api_key_in: []
api_specs:
- filename: snapto-link-openapi-generated.yml
  format: yaml
  label: Snapto API
  slug: snapto-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/snapto-link/openapi/_ae-authored/snapto-link-openapi-generated.yml
auth_types: []
description: Authentication schemes for Snapto API and MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Snapto Authentication
name_suffix: Authentication
oauth_flows: []
overview: Snapto declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Snapto
provider_slug: snapto-link
scheme_count: 2
schemes:
- evidence: 'The REST API takes the token in a header: curl https://snapto.link/api/v1/profiles \ -H "Authorization: Bearer YOUR_TOKEN" \ -H "Accept: application/json"'
  header: Authorization
  how_to_obtain: Create a token in the dashboard under Settings → API.
  location: header
  name: Authorization
  type: http-bearer
- evidence: 'The MCP server takes it in the URL, because most MCP clients cannot send custom headers: https://snapto.link/mcp/YOUR_TOKEN'
  how_to_obtain: Create a token in the dashboard under Settings → API.
  location: url
  name: MCP token in URL
  type: other
slug: snapto-link-authentication
source_filename: snapto-link-authentication.yml
source_heading: Authentication Profile
source_url: https://snapto.link/docs/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://snapto.link/docs/authentication\nsources:\n- https://snapto.link/docs/authentication\n- https://snapto.link/docs/quickstart\ndescription: Authentication schemes for Snapto API and MCP\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'The REST API takes the token in a header: curl https://snapto.link/api/v1/profiles \\ -H \"Authorization: Bearer YOUR_TOKEN\" \\ -H \"Accept:\n    application/json\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a token in the dashboard under Settings → API.\n- type: other\n  name: MCP token in URL\n  evidence: 'The MCP server takes it in the URL, because most MCP clients cannot send custom headers: https://snapto.link/mcp/YOUR_TOKEN'\n  location: url\n  how_to_obtain: Create a token in the dashboard under Settings → API.\ndocs: https://snapto.link/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/snapto-link/authentication/snapto-link-authentication.yml
summary_line: 2 schemes
tags:
- Link-in-bio
- AI Agents
- Analytics
- REST API
- MCP
---
