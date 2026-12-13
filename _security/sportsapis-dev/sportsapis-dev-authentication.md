---
anonymous_access: true
api_key_in: []
auth_types: []
description: No authentication. The MCP server is documented as "Streamable HTTP, no key, read-only" and answered initialize and tools/list anonymously on 2026-12-06; directory.json is a public GET. Replaces a 2026-12-05 file that recorded The Odds API's apiKey query parameter from a guide about a reviewed provider.
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: SportsAPIs.dev Authentication
name_suffix: Authentication
oauth_flows: []
overview: SportsAPIs.dev declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SportsAPIs.dev
provider_slug: sportsapis-dev
scheme_count: 1
schemes:
- evidence: anonymous initialize + tools/list returned 200 at https://sportsapis.dev/mcp
  type: none
slug: sportsapis-dev-authentication
source_filename: sportsapis-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://sportsapis.dev/llms.txt
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: https://sportsapis.dev/mcp\nsources:\n- https://sportsapis.dev/llms.txt\n- https://sportsapis.dev/mcp\ndescription: No authentication. The MCP server is documented as \"Streamable HTTP, no key, read-only\" and answered initialize and tools/list anonymously on 2026-12-06; directory.json is a public GET. Replaces a 2026-12-05 file that recorded The Odds API's apiKey query parameter from a guide about a reviewed provider.\nschemes:\n- type: none\n  evidence: anonymous initialize + tools/list returned 200 at https://sportsapis.dev/mcp\ndocs: https://sportsapis.dev/sports-mcp-servers#sportsapis-mcp\n"
source_yaml_url: https://artifacts.apis.io/sportsapis-dev/authentication/sportsapis-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Sports
- Odds
- Data
- Gambling
- Directory
- MCP
---
