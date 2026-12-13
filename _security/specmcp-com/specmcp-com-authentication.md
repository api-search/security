---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods described on the SpecMCP documentation pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: specmcp-com Authentication
name_suffix: Authentication
oauth_flows: []
overview: specmcp-com declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: specmcp-com
provider_slug: specmcp-com
scheme_count: 2
schemes:
- evidence: Add SpecMCP to Claude Code with OAuth or a personal access token.
  name: OAuth
  type: oauth2
- evidence: For clients that do not support OAuth, create a personal access token only when prompted and copy it immediately.
  name: Personal access token
  type: apiKey
slug: specmcp-com-authentication
source_filename: specmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.specmcp.com/docs/connect/claude
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.specmcp.com/docs/connect/claude\nsources:\n- https://docs.specmcp.com/docs/connect/claude\n- https://docs.specmcp.com/docs/get-started/quick-start\n- https://docs.specmcp.com/de/docs/get-started/quick-start\ndescription: Authentication methods described on the SpecMCP documentation pages.\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: Add SpecMCP to Claude Code with OAuth or a personal access token.\n- type: apiKey\n  name: Personal access token\n  evidence: For clients that do not support OAuth, create a personal access token only when prompted and copy it immediately.\ndocs: https://docs.specmcp.com/docs/connect/claude\n"
source_yaml_url: https://artifacts.apis.io/specmcp-com/authentication/specmcp-com-authentication.yml
summary_line: 2 schemes
tags:
- gematik
---
