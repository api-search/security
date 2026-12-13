---
anonymous_access: false
api_key_in: []
api_specs:
- filename: taasky-ai-openapi-generated.yml
  format: yaml
  label: Taasky API
  slug: taasky-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taasky-ai/openapi/_ae-authored/taasky-ai-openapi-generated.yml
auth_types: []
description: Authentication methods for Taasky
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Taasky Authentication
name_suffix: Authentication
oauth_flows: []
overview: Taasky declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Taasky
provider_slug: taasky-ai
scheme_count: 3
schemes:
- evidence: Send requests to `https://mcp.taasky.ai/mcp` with **no** `Authorization` header.
  name: Keyless
  type: other
- authorize_url: https://mcp.taasky.ai/authorize
  evidence: Connect to `https://mcp.taasky.ai/mcp/account`. It answers `401` with a `WWW-Authenticate` header, which is what tells an MCP client to start OAuth.
  flows:
  - authorization_code
  - refresh_token
  name: OAuth
  scopes:
  - negotiate
  - offline_access
  type: oauth2
- evidence: 'A key goes in every request as `Authorization: Bearer <key>`.'
  header: Authorization
  how_to_obtain: POST https://mcp.taasky.ai/keys
  location: header
  name: Key
  type: http-bearer
slug: taasky-ai-authentication
source_filename: taasky-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.taasky.ai/reference/authentication.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.taasky.ai/reference/authentication.md\nsources:\n- https://docs.taasky.ai/reference/authentication.md\n- https://docs.taasky.ai/reference/authentication\n- https://docs.taasky.ai/quickstart.md\ndescription: Authentication methods for Taasky\nschemes:\n- type: other\n  name: Keyless\n  evidence: Send requests to `https://mcp.taasky.ai/mcp` with **no** `Authorization` header.\n- type: oauth2\n  name: OAuth\n  evidence: Connect to `https://mcp.taasky.ai/mcp/account`. It answers `401` with a `WWW-Authenticate` header, which is what tells an MCP client\n    to start OAuth.\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://mcp.taasky.ai/authorize\n  scopes:\n  - negotiate\n  - offline_access\n- type: http-bearer\n  name: Key\n  evidence: 'A key goes in every request as `Authorization: Bearer <key>`.'\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: POST https://mcp.taasky.ai/keys\ndocs: https://docs.taasky.ai/reference/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/taasky-ai/authentication/taasky-ai-authentication.yml
summary_line: 3 schemes
tags:
- Artificial Intelligence
- MCP
- Scheduling
- Negotiation
- Automation
---
