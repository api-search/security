---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Postey
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Postey Authentication
name_suffix: Authentication
oauth_flows: []
overview: Postey declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Postey
provider_slug: postey-ai
scheme_count: 3
schemes:
- authorize_url: '.../authorize'
  evidence: A client that supports it registers itself, opens your browser, and you grant access.
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: Client registers, opens a browser, and the user grants access via the OAuth flow.
  name: OAuth
  type: oauth2
- evidence: 'Authentication Scheme: Bearer token via the Authorization header.'
  header: Authorization
  how_to_obtain: 'Obtain an access token from Postey and include it as "Authorization: Bearer <access_token>".'
  name: Bearer token
  type: http-bearer
- evidence: Prefer a key A client that can’t open a browser, such as a cron job or a server, sends an MCP key instead.
  header: X-API-Key
  how_to_obtain: Mint an MCP key in Postey under Settings → AI & Agents → Advanced and use it in the X-API-Key header.
  name: MCP key
  type: apiKey
slug: postey-ai-authentication
source_filename: postey-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://postey.ai/mcp
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://postey.ai/mcp\nsources:\n- https://postey.ai/mcp\n- https://postey.ai/docs/getting-started\n- https://postey.ai/blog/how-to-post-to-social-media-from-claude-full-setup\ndescription: Authentication methods for Postey\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: A client that supports it registers itself, opens your browser, and you grant access.\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: '.../authorize'\n  how_to_obtain: Client registers, opens a browser, and the user grants access via the OAuth flow.\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Authentication Scheme: Bearer token via the Authorization header.'\n  header: Authorization\n  how_to_obtain: 'Obtain an access token from Postey and include it as \"Authorization: Bearer <access_token>\".'\n- type: apiKey\n  name: MCP key\n  evidence: Prefer a key A client that can’t\
  \ open a browser, such as a cron job or a server, sends an MCP key instead.\n  header: X-API-Key\n  how_to_obtain: Mint an MCP key in Postey under Settings → AI & Agents → Advanced and use it in the X-API-Key header.\ndocs: https://postey.ai/mcp\n"
source_yaml_url: https://artifacts.apis.io/postey-ai/authentication/postey-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Social Media
- Artificial Intelligence
- Scheduling
- Collaboration
---
