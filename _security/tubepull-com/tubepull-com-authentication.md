---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for TubePull MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TubePull Authentication
name_suffix: Authentication
oauth_flows: []
overview: TubePull declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TubePull
provider_slug: tubepull-com
scheme_count: 2
schemes:
- evidence: 'Free (3/day): Authentication None .'
  how_to_obtain: No credentials required for the free tier.
  name: None
  type: other
- evidence: 'Pro ($4.99/mo): Authentication OAuth — modern clients (Claude.ai, Perplexity, ChatGPT, Cursor 2026+) auto-discover and walk you through sign-in. No header to copy.'
  how_to_obtain: Client opens a browser window, you sign in to TubePull, and the connection inherits your Pro subscription.
  name: OAuth
  scopes:
  - mcp:info
  - mcp:download
  - mcp:account
  type: oauth2
slug: tubepull-com-authentication
source_filename: tubepull-com-authentication.yml
source_heading: Authentication Profile
source_url: https://tubepull.com/setup-mcp
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tubepull.com/setup-mcp\nsources:\n- https://tubepull.com/setup-mcp\ndescription: Authentication methods for TubePull MCP\nschemes:\n- type: other\n  name: None\n  evidence: 'Free (3/day): Authentication None .'\n  how_to_obtain: No credentials required for the free tier.\n- type: oauth2\n  name: OAuth\n  evidence: 'Pro ($4.99/mo): Authentication OAuth — modern clients (Claude.ai, Perplexity, ChatGPT, Cursor 2026+) auto-discover and walk you through\n    sign-in. No header to copy.'\n  scopes:\n  - mcp:info\n  - mcp:download\n  - mcp:account\n  how_to_obtain: Client opens a browser window, you sign in to TubePull, and the connection inherits your Pro subscription.\ndocs: https://tubepull.com/setup-mcp\n"
source_yaml_url: https://artifacts.apis.io/tubepull-com/authentication/tubepull-com-authentication.yml
summary_line: 2 schemes
tags:
- Video Download
- Browser Tool
- Pro Subscription
- GIF Generator
- Audio Extraction
---
