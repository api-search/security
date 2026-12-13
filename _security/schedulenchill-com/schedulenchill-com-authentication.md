---
anonymous_access: false
api_key_in: []
api_specs:
- filename: schedulenchill-com-openapi-generated.yml
  format: yaml
  label: Schedule & Chill API
  slug: schedulenchill-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/schedulenchill-com/openapi/_ae-authored/schedulenchill-com-openapi-generated.yml
auth_types: []
description: 'Schedule & Chill supports two authentication methods: OAuth for AI tools and API‑key bearer tokens for the REST API.'
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Schedule & Chill Authentication
name_suffix: Authentication
oauth_flows: []
overview: Schedule & Chill declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Schedule & Chill
provider_slug: schedulenchill-com
scheme_count: 1
schemes:
- authorize_url: https://schedulenchill.com/mcp-oauth
  evidence: Authenticate Schedule & Chill with OAuth (one link, no key) or with an API key bearer token.
  flows:
  - authorization_code
  how_to_obtain: Add https://schedulenchill.com/mcp-oauth as a connector in Claude, ChatGPT, Cursor or VS Code and approve the consent screen.
  name: OAuth
  scopes:
  - mcp:use
  type: oauth2
slug: schedulenchill-com-authentication
source_filename: schedulenchill-com-authentication.yml
source_heading: Authentication Profile
source_url: https://schedulenchill.com/help/developers/authentication
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://schedulenchill.com/help/developers/authentication\nsources:\n- https://schedulenchill.com/help/developers/authentication\n- https://schedulenchill.com/help/developers/rest-api/api-keys\n- https://schedulenchill.com/help/developers/quickstart\ndescription: 'Schedule & Chill supports two authentication methods: OAuth for AI tools and API‑key bearer tokens for the REST API.'\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: Authenticate Schedule & Chill with OAuth (one link, no key) or with an API key bearer token.\n  flows:\n  - authorization_code\n  authorize_url: https://schedulenchill.com/mcp-oauth\n  scopes:\n  - mcp:use\n  how_to_obtain: Add https://schedulenchill.com/mcp-oauth as a connector in Claude, ChatGPT, Cursor or VS Code and approve the consent screen.\ndocs: https://schedulenchill.com/help/developers/authentication\nnote: 1 extracted row(s) were dropped\
  \ because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/schedulenchill-com/authentication/schedulenchill-com-authentication.yml
summary_line: 1 scheme
tags:
- Social Media
- Scheduling
- Free
- MCP
---
