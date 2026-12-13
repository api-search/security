---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for REIzer MCP API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: REIzer Authentication
name_suffix: Authentication
oauth_flows: []
overview: REIzer declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: REIzer
provider_slug: reizer-io
scheme_count: 1
schemes:
- evidence: Authentication Sign in when needed , OAuth client Register automatically .
  flows:
  - authorization_code
  how_to_obtain: Sign in when needed via the REIzer account; the client registers automatically.
  name: REIzer OAuth
  type: oauth2
slug: reizer-io-authentication
source_filename: reizer-io-authentication.yml
source_heading: Authentication Profile
source_url: https://reizer.io/docs/mcp/setup/
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://reizer.io/docs/mcp/setup/\nsources:\n- https://reizer.io/docs/mcp/setup/\ndescription: Authentication for REIzer MCP API\nschemes:\n- type: oauth2\n  name: REIzer OAuth\n  evidence: Authentication Sign in when needed , OAuth client Register automatically .\n  flows:\n  - authorization_code\n  how_to_obtain: Sign in when needed via the REIzer account; the client registers automatically.\ndocs: https://reizer.io/docs/mcp/setup/\n"
source_yaml_url: https://artifacts.apis.io/reizer-io/authentication/reizer-io-authentication.yml
summary_line: 1 scheme
tags:
- Real Estate
- Investment
- Analytics
- Fintech
---
