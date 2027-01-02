---
anonymous_access: false
api_key_in: []
api_specs:
- filename: startwave-io-openapi-generated.yml
  format: yaml
  label: Startwave API
  slug: startwave-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startwave-io/openapi/_ae-authored/startwave-io-openapi-generated.yml
auth_types:
- oauth2
description: Startwave uses OAuth 2.1 with PKCE for authentication; the user signs in via their browser and no static key or token is provided.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Startwave Authentication
name_suffix: Authentication
oauth_flows: []
overview: Startwave secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Startwave
provider_slug: startwave-io
scheme_count: 1
schemes:
- authorize_url: https://api.startwave.io/.well-known/oauth-protected-resource/mcp
  evidence: Sign-in is standard MCP authorization (OAuth 2.1 with PKCE).
  flows:
  - authorization_code
  how_to_obtain: User initiates authentication through the tool, which opens a browser to the Startwave sign‑in page; after successful sign‑in the OAuth flow completes automatically.
  name: OAuth 2.1 with PKCE
  type: oauth2
slug: startwave-io-authentication
source_filename: startwave-io-authentication.yml
source_heading: Authentication Profile
source_url: https://startwave.io/setup.md
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://startwave.io/setup.md\nsources:\n- https://startwave.io/setup.md\ndescription: Startwave uses OAuth 2.1 with PKCE for authentication; the user signs in via their browser and no static key or token is provided.\nschemes:\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  evidence: Sign-in is standard MCP authorization (OAuth 2.1 with PKCE).\n  flows:\n  - authorization_code\n  authorize_url: https://api.startwave.io/.well-known/oauth-protected-resource/mcp\n  how_to_obtain: User initiates authentication through the tool, which opens a browser to the Startwave sign‑in page; after successful sign‑in\n    the OAuth flow completes automatically.\ndocs: https://startwave.io/setup.md\n"
source_yaml_url: https://artifacts.apis.io/startwave-io/authentication/startwave-io-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Company
- Marketing
- Lead-Generation
- Sales-Automation
- B2B
---
