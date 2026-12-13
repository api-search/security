---
anonymous_access: false
api_key_in: []
api_specs:
- filename: repage-app-openapi-generated.yml
  format: yaml
  label: Repage API
  slug: repage-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/repage-app/openapi/_ae-authored/repage-app-openapi-generated.yml
auth_types: []
description: Authentication methods for Repage MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Repage Authentication
name_suffix: Authentication
oauth_flows: []
overview: Repage declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Repage
provider_slug: repage-app
scheme_count: 2
schemes:
- evidence: It authenticates with OAuth — when prompted, open the authorization URL so I can sign in with Google.
  flows:
  - authorization_code
  how_to_obtain: Sign in with Google via the browser‑opened OAuth flow; the token is stored locally by the client.
  name: Google OAuth
  type: oauth2
- evidence: 'You can create an API key on your dashboard and pass it as an Authorization: Bearer <key> header instead.'
  header: 'Authorization: Bearer <key>'
  how_to_obtain: Create an API key on the Repage dashboard.
  location: header
  name: API key
  type: apiKey
slug: repage-app-authentication
source_filename: repage-app-authentication.yml
source_heading: Authentication Profile
source_url: https://www.repage.app/docs/mcp/claude-code
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.repage.app/docs/mcp/claude-code\nsources:\n- https://www.repage.app/docs/mcp/claude-code\n- https://www.repage.app/docs/mcp/claude-ai\n- https://www.repage.app/docs/mcp\ndescription: Authentication methods for Repage MCP\nschemes:\n- type: oauth2\n  name: Google OAuth\n  evidence: It authenticates with OAuth — when prompted, open the authorization URL so I can sign in with Google.\n  flows:\n  - authorization_code\n  how_to_obtain: Sign in with Google via the browser‑opened OAuth flow; the token is stored locally by the client.\n- type: apiKey\n  name: API key\n  evidence: 'You can create an API key on your dashboard and pass it as an Authorization: Bearer <key> header instead.'\n  location: header\n  header: 'Authorization: Bearer <key>'\n  how_to_obtain: Create an API key on the Repage dashboard.\ndocs: https://www.repage.app/docs/mcp/claude-code\n"
source_yaml_url: https://artifacts.apis.io/repage-app/authentication/repage-app-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Documents
- Collaboration
- AI Integration
- Productivity
---
