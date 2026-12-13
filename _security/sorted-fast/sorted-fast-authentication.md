---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sorted-fast-openapi-generated.yml
  format: yaml
  label: Sorted Technologies Inc. API
  slug: sorted-fast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sorted-fast/openapi/_ae-authored/sorted-fast-openapi-generated.yml
auth_types: []
description: Authentication methods for Sorted Technologies Inc. MCP endpoint
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sorted Technologies Inc. Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sorted Technologies Inc. declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sorted Technologies Inc.
provider_slug: sorted-fast
scheme_count: 2
schemes:
- authorize_url: https://sorted.fast/.well-known/oauth-protected-resource
  evidence: Authenticate with OAuth or an API token.
  flows:
  - authorization_code
  how_to_obtain: The client discovers the protected‑resource metadata at /.well-known/oauth-protected-resource, follows the browser login and consent flow, and receives an OAuth 2.1 access token.
  name: OAuth
  type: oauth2
- evidence: 'Authorization: Bearer <api_key>'
  header: Authorization
  how_to_obtain: Mint a key from the Sorted dashboard and present it as a Bearer token in the Authorization header.
  location: header
  name: API token
  type: apiKey
slug: sorted-fast-authentication
source_filename: sorted-fast-authentication.yml
source_heading: Authentication Profile
source_url: https://sorted.fast/docs/mcp-setup
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sorted.fast/docs/mcp-setup\nsources:\n- https://sorted.fast/docs/mcp-setup\ndescription: Authentication methods for Sorted Technologies Inc. MCP endpoint\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: Authenticate with OAuth or an API token.\n  flows:\n  - authorization_code\n  authorize_url: https://sorted.fast/.well-known/oauth-protected-resource\n  how_to_obtain: The client discovers the protected‑resource metadata at /.well-known/oauth-protected-resource, follows the browser login and\n    consent flow, and receives an OAuth 2.1 access token.\n- type: apiKey\n  name: API token\n  evidence: 'Authorization: Bearer <api_key>'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a key from the Sorted dashboard and present it as a Bearer token in the Authorization header.\ndocs: https://sorted.fast/docs/mcp-setup\n"
source_yaml_url: https://artifacts.apis.io/sorted-fast/authentication/sorted-fast-authentication.yml
summary_line: 2 schemes
tags:
- Event Registration
- API Platform
- Telecommunications
- BEAM
- Dynamic Pricing
---
