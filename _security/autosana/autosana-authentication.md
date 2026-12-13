---
anonymous_access: false
api_key_in: []
api_specs:
- filename: autosana-openapi-generated.yml
  format: yaml
  label: Autosana API
  slug: autosana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autosana/openapi/_ae-authored/autosana-openapi-generated.yml
auth_types: []
description: Authentication methods for Autosana APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Autosana Authentication
name_suffix: Authentication
oauth_flows: []
overview: Autosana declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Autosana
provider_slug: autosana
scheme_count: 2
schemes:
- evidence: All requests require an API key in the `X-API-Key` header.
  header: X-API-Key
  how_to_obtain: Create a key in the Autosana dashboard or via the CLI (`autosana login`).
  location: header
  name: API Key
  type: apiKey
- applies_to: https://mcp.autosana.ai/mcp
  authorization_servers:
  - https://jwvmttqclexlhnhfxuyq.supabase.co/auth/v1
  discovery: https://mcp.autosana.ai/.well-known/oauth-protected-resource/mcp
  evidence: Connect Autosana with your existing account using OAuth (browser sign-in).
  name: MCP OAuth
  scopes:
  - openid
  - email
  - profile
  type: oauth2
slug: autosana-authentication
source_filename: autosana-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.autosana.ai/api-keys.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.autosana.ai/api-keys.md\nsources:\n- https://docs.autosana.ai/api-keys.md\n- https://docs.autosana.ai/quickstart.md\n- https://docs.autosana.ai/mcp-setup.md\n- https://mcp.autosana.ai/.well-known/oauth-protected-resource/mcp\ndescription: Authentication methods for Autosana APIs\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: All requests require an API key in the `X-API-Key` header.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a key in the Autosana dashboard or via the CLI (`autosana login`).\n- type: oauth2\n  name: MCP OAuth\n  applies_to: https://mcp.autosana.ai/mcp\n  evidence: Connect Autosana with your existing account using OAuth (browser sign-in).\n  authorization_servers:\n  - https://jwvmttqclexlhnhfxuyq.supabase.co/auth/v1\n  scopes:\n  - openid\n  - email\n  - profile\n  discovery: https://mcp.autosana.ai/.well-known/oauth-protected-resource/mcp\n\
  docs: https://docs.autosana.ai/api-reference.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/autosana/authentication/autosana-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Testing
- End-to-End Testing
- Mobile Testing
- Quality Assurance
- Artificial Intelligence
- MCP
- CI/CD
---
