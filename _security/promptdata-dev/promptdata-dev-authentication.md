---
anonymous_access: false
api_key_in: []
api_specs:
- filename: promptdata-dev-api-openapi.json
  format: json
  label: PromptData API API
  slug: promptdata-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptdata-dev/openapi/_original/promptdata-dev-api-openapi.json
auth_types: []
description: Authentication for PromptData’s REST API uses an API key sent as a Bearer token in the Authorization header. The MCP server used for sign‑in requires no credentials.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PromptData Authentication
name_suffix: Authentication
oauth_flows: []
overview: PromptData declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PromptData
provider_slug: promptdata-dev
scheme_count: 2
schemes:
- evidence: Keys start with `pd_live_`.
  header: Authorization
  how_to_obtain: Create an API key in the dashboard; keys start with pd_live_.
  location: header
  name: PromptData API key
  type: http-bearer
- evidence: Add that URL to your client, with no header, and sign in when the client asks.
  how_to_obtain: The client opens a PromptData sign‑in page where the user logs in and approves access.
  name: MCP server sign‑in
  type: other
slug: promptdata-dev-authentication
source_filename: promptdata-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://promptdata.dev/setup.md
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://promptdata.dev/setup.md\nsources:\n- https://promptdata.dev/setup.md\n- https://promptdata.dev/docs/quickstart-agents.md\n- https://promptdata.dev/docs/quickstart-api.md\n- https://promptdata.dev/docs/quickstart-agents\ndescription: Authentication for PromptData’s REST API uses an API key sent as a Bearer token in the Authorization header. The MCP server used\n  for sign‑in requires no credentials.\nschemes:\n- type: http-bearer\n  name: PromptData API key\n  evidence: Keys start with `pd_live_`.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the dashboard; keys start with pd_live_.\n- type: other\n  name: MCP server sign‑in\n  evidence: Add that URL to your client, with no header, and sign in when the client asks.\n  how_to_obtain: The client opens a PromptData sign‑in page where the user logs in and approves access.\ndocs: https://promptdata.dev/setup.md\n"
source_yaml_url: https://artifacts.apis.io/promptdata-dev/authentication/promptdata-dev-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Agent Integration
- No‑subscription pricing
---
