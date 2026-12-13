---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mint-gg-api-openapi.json
  format: json
  label: Mint Public API API
  slug: mint-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mint-gg/openapi/_original/mint-gg-api-openapi.json
auth_types: []
description: Authentication methods as documented on Mint pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Mint Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mint declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Mint
provider_slug: mint-gg
scheme_count: 2
schemes:
- evidence: "Send the API key in every request:\ncurl https://api.mint.gg/v1/me \\\n -H \"Authorization: Bearer $MINT_API_KEY \""
  header: Authorization
  how_to_obtain: Create a live key at Mint Platform → API keys.
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Mint‑approved installed integrations can send a short‑lived OAuth access token in the same Bearer header. They use Authorization Code with S256 PKCE, the resource https://api.mint.gg , and one or both asset permissions:'
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: The integration receives its public client ID and exact callback URLs from Mint; no client secret is used.
  location: header
  name: OAuth
  scopes:
  - mint:assets:read
  - mint:assets:generate
  type: oauth2
slug: mint-gg-authentication
source_filename: mint-gg-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.mint.gg/developers/authentication-and-retries
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.mint.gg/developers/authentication-and-retries\nsources:\n- https://docs.mint.gg/developers/authentication-and-retries\n- https://docs.mint.gg/developers/quickstart\ndescription: Authentication methods as documented on Mint pages.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: \"Send the API key in every request:\\ncurl https://api.mint.gg/v1/me \\\\\\n -H \\\"Authorization: Bearer $MINT_API_KEY \\\"\"\n  location: header\n  header: Authorization\n  how_to_obtain: Create a live key at Mint Platform → API keys.\n- type: oauth2\n  name: OAuth\n  evidence: 'Mint‑approved installed integrations can send a short‑lived OAuth access token in the same Bearer header. They use Authorization\n    Code with S256 PKCE, the resource https://api.mint.gg , and one or both asset permissions:'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n\
  \  scopes:\n  - mint:assets:read\n  - mint:assets:generate\n  how_to_obtain: The integration receives its public client ID and exact callback URLs from Mint; no client secret is used.\ndocs: https://docs.mint.gg/developers/authentication-and-retries\n"
source_yaml_url: https://artifacts.apis.io/mint-gg/authentication/mint-gg-authentication.yml
summary_line: 2 schemes
tags:
- Company
- 3D
- Generation
- MCP
- Text-to-3D
---
