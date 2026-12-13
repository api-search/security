---
anonymous_access: false
api_key_in: []
api_specs:
- filename: roaduser-tools-openapi-generated.yml
  format: yaml
  label: Road User Tools API
  slug: roaduser-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/roaduser-tools/openapi/_ae-authored/roaduser-tools-openapi-generated.yml
auth_types: []
description: Authentication methods for Road User Tools API and MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Road User Tools Authentication
name_suffix: Authentication
oauth_flows: []
overview: Road User Tools declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Road User Tools
provider_slug: roaduser-tools
scheme_count: 2
schemes:
- evidence: Applications, services, scripts and manual integrations use a Road User Tools API key sent as a Bearer token.
  header: Authorization
  how_to_obtain: Create an API key via the account page.
  location: header
  name: API Key
  type: http-bearer
- evidence: Interactive AI clients connect to the MCP server and authorize access in the browser with OAuth.
  how_to_obtain: Sign in through the browser authorization page when prompted.
  name: OAuth (browser sign‑in)
  type: oauth2
slug: roaduser-tools-authentication
source_filename: roaduser-tools-authentication.yml
source_heading: Authentication Profile
source_url: https://roaduser.tools/api/docs/
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://roaduser.tools/api/docs/\nsources:\n- https://roaduser.tools/api/docs/\n- https://roaduser.tools/api/docs/mcp/\ndescription: Authentication methods for Road User Tools API and MCP\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Applications, services, scripts and manual integrations use a Road User Tools API key sent as a Bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key via the account page.\n- type: oauth2\n  name: OAuth (browser sign‑in)\n  evidence: Interactive AI clients connect to the MCP server and authorize access in the browser with OAuth.\n  how_to_obtain: Sign in through the browser authorization page when prompted.\ndocs: https://roaduser.tools/api/docs/\n"
source_yaml_url: https://artifacts.apis.io/roaduser-tools/authentication/roaduser-tools-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Tools
- Calculators
- Fuel
- Vehicles
- Journey
---
