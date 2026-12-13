---
anonymous_access: false
api_key_in: []
auth_types: []
description: SKULayer authentication uses API tokens passed as a Bearer token in the Authorization header or as a query parameter.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SKULayer Ltd Authentication
name_suffix: Authentication
oauth_flows: []
overview: SKULayer Ltd declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SKULayer Ltd
provider_slug: skulayer-com
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer skl_your_token_here'
  header: Authorization
  how_to_obtain: Create an API token in the SKULayer app under Account → API tokens.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: A client that can send neither a header nor complete a sign-in can append ?token=skl_your_token_here to the URL.
  how_to_obtain: Create an API token in the SKULayer app under Account → API tokens.
  location: query
  name: Token query parameter
  type: apiKey
slug: skulayer-com-authentication
source_filename: skulayer-com-authentication.yml
source_heading: Authentication Profile
source_url: https://skulayer.com/docs/mcp/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://skulayer.com/docs/mcp/\nsources:\n- https://skulayer.com/docs/mcp/\ndescription: SKULayer authentication uses API tokens passed as a Bearer token in the Authorization header or as a query parameter.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Authorization: Bearer skl_your_token_here'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API token in the SKULayer app under Account → API tokens.\n- type: apiKey\n  name: Token query parameter\n  evidence: A client that can send neither a header nor complete a sign-in can append ?token=skl_your_token_here to the URL.\n  location: query\n  how_to_obtain: Create an API token in the SKULayer app under Account → API tokens.\nnote: No OAuth flows, JWT, HMAC, MTLS, or other authentication methods are documented on the page.\ndocs: https://skulayer.com/docs/mcp/\n"
source_yaml_url: https://artifacts.apis.io/skulayer-com/authentication/skulayer-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- E-Commerce
- Feed Optimization
- Artificial Intelligence
- Retail
---
