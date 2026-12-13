---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pirateskills-com-discovery-api-openapi.yml
  format: yaml
  label: Pirate Skills Discovery API
  slug: pirateskills-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirateskills-com/openapi/pirateskills-com-discovery-api-openapi.yml
- filename: pirateskills-com-public-tools-api-openapi.yml
  format: yaml
  label: Pirate Skills Public tools API
  slug: pirateskills-com-public-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pirateskills-com/openapi/pirateskills-com-public-tools-api-openapi.yml
auth_types: []
description: Authentication methods published for Pirate Skills
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pirate Skills Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pirate Skills declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pirate Skills
provider_slug: pirateskills-com
scheme_count: 1
schemes:
- authorize_url: https://clerk.pirateskills.com/oauth/authorize
  evidence: OAuth sign‑in (Claude.ai, ChatGPT, Cursor and other MCP clients) – the person signs in with their Pirate Skills account in their browser.
  flows:
  - authorization_code
  how_to_obtain: Clients register themselves (dynamic client registration) at https://clerk.pirateskills.com/oauth/register and then use the authorization‑code flow with PKCE (S256).
  name: OAuth sign‑in
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
slug: pirateskills-com-authentication
source_filename: pirateskills-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pirateskills.com/auth.md
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pirateskills.com/auth.md\nsources:\n- https://pirateskills.com/auth.md\n- https://pirateskills.com/docs/sign-in\n- https://pirateskills.com/docs/quickstart\n- https://pirateskills.com/docs/quickstart.md\ndescription: Authentication methods published for Pirate Skills\nschemes:\n- type: oauth2\n  name: OAuth sign‑in\n  evidence: OAuth sign‑in (Claude.ai, ChatGPT, Cursor and other MCP clients) – the person signs in with their Pirate Skills account in their browser.\n  flows:\n  - authorization_code\n  authorize_url: https://clerk.pirateskills.com/oauth/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  how_to_obtain: Clients register themselves (dynamic client registration) at https://clerk.pirateskills.com/oauth/register and then use the authorization‑code\n    flow with PKCE (S256).\ndocs: https://pirateskills.com/auth.md\nnote: 1 extracted row(s)\
  \ were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/pirateskills-com/authentication/pirateskills-com-authentication.yml
summary_line: 1 scheme
tags:
- Growth Marketing
- Startups
- Community
- Education
- Germany
---
