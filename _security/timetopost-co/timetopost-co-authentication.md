---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods as documented for TimeToPost.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: TimeToPost Authentication
name_suffix: Authentication
oauth_flows: []
overview: TimeToPost declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: TimeToPost
provider_slug: timetopost-co
scheme_count: 2
schemes:
- evidence: 'Send it as a Bearer token on every request: Authorization: Bearer ttp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'
  header: Authorization
  how_to_obtain: Create a personal API token in the dashboard under Settings → API.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Connect any MCP client to https://api.timetopost.co/mcp with OAuth (no API keys).
  flows:
  - authorization_code
  how_to_obtain: Authorize via browser sign‑in; a 6‑digit code is sent to your email and you approve access.
  name: MCP OAuth
  type: oauth2
slug: timetopost-co-authentication
source_filename: timetopost-co-authentication.yml
source_heading: Authentication Profile
source_url: https://timetopost.co/docs/api-tokens-media-uploads/
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://timetopost.co/docs/api-tokens-media-uploads/\nsources:\n- https://timetopost.co/docs/api-tokens-media-uploads/\n- https://timetopost.co/docs/api/\n- https://timetopost.co/docs/getting-started/\n- https://timetopost.co/mcp/\ndescription: Authentication methods as documented for TimeToPost.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Send it as a Bearer token on every request: Authorization: Bearer ttp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a personal API token in the dashboard under Settings → API.\n- type: oauth2\n  name: MCP OAuth\n  evidence: Connect any MCP client to https://api.timetopost.co/mcp with OAuth (no API keys).\n  flows:\n  - authorization_code\n  how_to_obtain: Authorize via browser sign‑in; a 6‑digit code is sent to your email and you approve access.\n\
  docs: https://timetopost.co/docs/api-tokens-media-uploads/\n"
source_yaml_url: https://artifacts.apis.io/timetopost-co/authentication/timetopost-co-authentication.yml
summary_line: 2 schemes
tags:
- Social Media
- Scheduling
- Automation
- Artificial Intelligence
- Marketing
- Company
---
