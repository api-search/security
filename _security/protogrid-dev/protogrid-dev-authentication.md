---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication for Protogrid API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Protogrid Authentication
name_suffix: Authentication
oauth_flows: []
overview: Protogrid declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Protogrid
provider_slug: protogrid-dev
scheme_count: 2
schemes:
- evidence: 'Use X-API-Key: pgk_… or Authorization: Bearer pgk_… .'
  header: X-API-Key
  how_to_obtain: Sign in with GitHub at protogrid.dev/account and create a key.
  location: header
  name: X-API-Key
  type: apiKey
- evidence: 'Use X-API-Key: pgk_… or Authorization: Bearer pgk_… .'
  header: Authorization
  how_to_obtain: Sign in with GitHub at protogrid.dev/account and create a key.
  location: header
  name: Authorization
  type: http-bearer
slug: protogrid-dev-authentication
source_filename: protogrid-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.protogrid.dev/reference/api-keys
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.protogrid.dev/reference/api-keys\nsources:\n- https://docs.protogrid.dev/reference/api-keys\ndescription: Authentication for Protogrid API\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Use X-API-Key: pgk_… or Authorization: Bearer pgk_… .'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Sign in with GitHub at protogrid.dev/account and create a key.\n- type: http-bearer\n  name: Authorization\n  evidence: 'Use X-API-Key: pgk_… or Authorization: Bearer pgk_… .'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in with GitHub at protogrid.dev/account and create a key.\ndocs: https://docs.protogrid.dev/reference/api-keys\n"
source_yaml_url: https://artifacts.apis.io/protogrid-dev/authentication/protogrid-dev-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Registry
- Artificial Intelligence
- Agents
- MCP
---
