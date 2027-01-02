---
anonymous_access: false
api_key_in: []
api_specs:
- filename: storyframe-io-agent-api-api-openapi.yml
  format: yaml
  label: StoryFrame Agent API
  slug: storyframe-io-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storyframe-io/openapi/storyframe-io-agent-api-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: Authentication methods for StoryFrame MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: StoryFrame Authentication
name_suffix: Authentication
oauth_flows: []
overview: StoryFrame secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: StoryFrame
provider_slug: storyframe-io
scheme_count: 2
schemes:
- evidence: To use a key instead, send it in the X-StoryFrame-Agent-Key header.
  header: X-StoryFrame-Agent-Key
  how_to_obtain: Generate a key in StoryFrame Settings → Agent access; the key is shown once and can be copied.
  location: header
  name: StoryFrame Agent Key
  type: apiKey
- evidence: 'Most apps connect by signing in : the app sends you to StoryFrame, you sign in and choose Connect.'
  how_to_obtain: Sign in to StoryFrame via the provided sign‑in link and choose Connect.
  name: StoryFrame OAuth
  type: oauth2
slug: storyframe-io-authentication
source_filename: storyframe-io-authentication.yml
source_heading: Authentication Profile
source_url: https://storyframe.io/docs/mcp
source_yaml: "generated: '2026-12-31'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://storyframe.io/docs/mcp\nsources:\n- https://storyframe.io/docs/mcp\ndescription: Authentication methods for StoryFrame MCP\nschemes:\n- type: apiKey\n  name: StoryFrame Agent Key\n  evidence: To use a key instead, send it in the X-StoryFrame-Agent-Key header.\n  location: header\n  header: X-StoryFrame-Agent-Key\n  how_to_obtain: Generate a key in StoryFrame Settings → Agent access; the key is shown once and can be copied.\n- type: oauth2\n  name: StoryFrame OAuth\n  evidence: 'Most apps connect by signing in : the app sends you to StoryFrame, you sign in and choose Connect.'\n  how_to_obtain: Sign in to StoryFrame via the provided sign‑in link and choose Connect.\ndocs: https://storyframe.io/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/storyframe-io/authentication/storyframe-io-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Market Signals
- Startup Resources
- Credit Pricing
---
