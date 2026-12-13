---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Whooshly MCP API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Whooshly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Whooshly declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Whooshly
provider_slug: whooshly-co
scheme_count: 1
schemes:
- evidence: Add the MCP server Use the generated command or send the token as an Authorization Bearer header.
  header: Authorization
  how_to_obtain: Create a manual token in Agent access in the dashboard and copy it.
  location: header
  name: Bearer token
  type: http-bearer
slug: whooshly-co-authentication
source_filename: whooshly-co-authentication.yml
source_heading: Authentication Profile
source_url: https://whooshly.co/docs/agents/mcp-quickstart
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://whooshly.co/docs/agents/mcp-quickstart\nsources:\n- https://whooshly.co/docs/agents/mcp-quickstart\n- https://whooshly.co/docs/getting-started\ndescription: Authentication for Whooshly MCP API\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Add the MCP server Use the generated command or send the token as an Authorization Bearer header.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a manual token in Agent access in the dashboard and copy it.\nnote: OAuth authentication is mentioned but no token or authorize URLs, flows, or scopes are provided on the pages.\ndocs: https://whooshly.co/docs/agents/mcp-quickstart\n"
source_yaml_url: https://artifacts.apis.io/whooshly-co/authentication/whooshly-co-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Marketing
- Link Shortener
- QR Codes
- UTMBuilder
---
