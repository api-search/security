---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eloedge-com-openapi-generated.yml
  format: yaml
  label: eloedge-com API
  slug: eloedge-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloedge-com/openapi/_ae-authored/eloedge-com-openapi-generated.yml
auth_types: []
description: Authentication methods for EloEdge as documented on the provider pages.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: EloEdge Authentication
name_suffix: Authentication
oauth_flows: []
overview: EloEdge declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: EloEdge
provider_slug: eloedge-com
scheme_count: 1
schemes:
- evidence: 'Create one at https://eloedge.com/account (requires Plus, Pro, or Lifetime) and send `Authorization: Bearer ek_your_key`.'
  header: Authorization
  how_to_obtain: Generate a static API key (`ek_...`) in the user account page.
  location: header
  name: API Key
  type: http-bearer
slug: eloedge-com-authentication
source_filename: eloedge-com-authentication.yml
source_heading: Authentication Profile
source_url: https://eloedge.com/auth.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://eloedge.com/auth.md\nsources:\n- https://eloedge.com/auth.md\n- https://eloedge.com/mcp-quickstart.md\ndescription: Authentication methods for EloEdge as documented on the provider pages.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: 'Create one at https://eloedge.com/account (requires Plus, Pro, or Lifetime) and send `Authorization: Bearer ek_your_key`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a static API key (`ek_...`) in the user account page.\ndocs: https://eloedge.com/auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/eloedge-com/authentication/eloedge-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Prediction-Market
- Trading-Agent
- MCP
- Data Feed
- Platform
---
