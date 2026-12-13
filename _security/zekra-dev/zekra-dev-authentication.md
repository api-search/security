---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zekra-dev-account-api-openapi.yml
  format: yaml
  label: Zekra Account API
  slug: zekra-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zekra-dev/openapi/zekra-dev-account-api-openapi.yml
- filename: zekra-dev-admin-api-openapi.yml
  format: yaml
  label: Zekra Admin API
  slug: zekra-dev-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zekra-dev/openapi/zekra-dev-admin-api-openapi.yml
auth_types: []
description: Authentication for Zekra is performed using an access token (cbt_…) that must be sent in the X‑Zekra‑Token HTTP header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zekra Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zekra declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zekra
provider_slug: zekra-dev
scheme_count: 1
schemes:
- evidence: Agents authenticate with an access token ( cbt_… ) sent in the X-Zekra-Token header.
  header: X-Zekra-Token
  how_to_obtain: Create a session token in the console (Brain → Sessions → Launch a session) or mint tokens via Admin → Tokens, the API (POST /api/brain/tokens), or the CLI (zekra auth token new).
  location: header
  name: X-Zekra-Token
  type: apiKey
slug: zekra-dev-authentication
source_filename: zekra-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://zekra.dev/en/docs/quickstart
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://zekra.dev/en/docs/quickstart\nsources:\n- https://zekra.dev/en/docs/quickstart\n- https://zekra.dev/en/docs\ndescription: Authentication for Zekra is performed using an access token (cbt_…) that must be sent in the X‑Zekra‑Token HTTP header.\nschemes:\n- type: apiKey\n  name: X-Zekra-Token\n  evidence: Agents authenticate with an access token ( cbt_… ) sent in the X-Zekra-Token header.\n  location: header\n  header: X-Zekra-Token\n  how_to_obtain: Create a session token in the console (Brain → Sessions → Launch a session) or mint tokens via Admin → Tokens, the API (POST\n    /api/brain/tokens), or the CLI (zekra auth token new).\nnote: No OAuth2 flows, HTTP Bearer, HTTP Basic, JWT, HMAC, mTLS, or other schemes are documented on the provided pages.\ndocs: https://zekra.dev/en/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/zekra-dev/authentication/zekra-dev-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Memory
- MCP
- Vector Search
- Open Source
---
