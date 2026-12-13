---
anonymous_access: false
api_key_in: []
api_specs:
- filename: trymimetic-com-openapi-generated.yml
  format: yaml
  label: Mimetic API
  slug: trymimetic-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trymimetic-com/openapi/_ae-authored/trymimetic-com-openapi-generated.yml
auth_types: []
description: Authentication schemes for Mimetic MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mimetic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mimetic declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mimetic
provider_slug: trymimetic-com
scheme_count: 1
schemes:
- evidence: 'Every app connects to the same hosted server and signs you in with OAuth:'
  header: Authorization
  how_to_obtain: OAuth sign‑in flow
  location: header
  name: OAuth2
  scopes:
  - mcp:read
  - mcp:write
  type: oauth2
slug: trymimetic-com-authentication
source_filename: trymimetic-com-authentication.yml
source_heading: Authentication Profile
source_url: https://mcp.trymimetic.com/.well-known/oauth-protected-resource/mcp
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://mcp.trymimetic.com/.well-known/oauth-protected-resource/mcp\nsources:\n- https://mcp.trymimetic.com/.well-known/oauth-protected-resource/mcp\n- https://github.com/mimeticinc/mim-cli\n- https://trymimetic.com/guides/conversion-tracking-setup\n- https://trymimetic.com/guides/conversion-tracking-setup.md\ndescription: Authentication schemes for Mimetic MCP\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: 'Every app connects to the same hosted server and signs you in with OAuth:'\n  location: header\n  header: Authorization\n  scopes:\n  - mcp:read\n  - mcp:write\n  how_to_obtain: OAuth sign‑in flow\ndocs: https://mcp.trymimetic.com/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/trymimetic-com/authentication/trymimetic-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- E-Commerce
- Monitoring
- Analytics
- Growth
---
