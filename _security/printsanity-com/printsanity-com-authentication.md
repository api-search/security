---
anonymous_access: false
api_key_in: []
auth_types: []
description: The server speaks MCP over HTTP at https://printsanity.com/mcp , with your key as a bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PrintSanity Authentication
name_suffix: Authentication
oauth_flows: []
overview: PrintSanity declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PrintSanity
provider_slug: printsanity-com
scheme_count: 1
schemes:
- evidence: The server speaks MCP over HTTP at https://printsanity.com/mcp , with your key as a bearer token.
  header: Authorization
  how_to_obtain: Get a free key by providing your email address on the developer page.
  location: header
  name: Bearer token
  type: http-bearer
slug: printsanity-com-authentication
source_filename: printsanity-com-authentication.yml
source_heading: Authentication Profile
source_url: https://printsanity.com/developers
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://printsanity.com/developers\nsources:\n- https://printsanity.com/developers\ndescription: The server speaks MCP over HTTP at https://printsanity.com/mcp , with your key as a bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: The server speaks MCP over HTTP at https://printsanity.com/mcp , with your key as a bearer token.\n  location: header\n  header: Authorization\n  how_to_obtain: Get a free key by providing your email address on the developer page.\ndocs: https://printsanity.com/developers\n"
source_yaml_url: https://artifacts.apis.io/printsanity-com/authentication/printsanity-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
---
