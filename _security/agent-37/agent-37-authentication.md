---
anonymous_access: false
api_key_in: []
api_specs:
- filename: agent-37-openapi-generated.yml
  format: yaml
  label: Agent 37 API
  slug: agent-37-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agent-37/openapi/_ae-authored/agent-37-openapi-generated.yml
auth_types: []
description: 'Agent 37 uses two authentication methods: a bearer token passed in the Authorization header for API calls, and an X‑Agent37‑Key header for sandbox and preview URLs.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Agent 37 Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agent 37 declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Agent 37
provider_slug: agent-37
scheme_count: 2
schemes:
- evidence: 'api.agent37.com uses Authorization: Bearer .'
  header: Authorization
  how_to_obtain: Obtain an API key (e.g., sk_live_…) from the Agent 37 dashboard and use it as the bearer token.
  location: header
  name: Authorization
  type: http-bearer
- evidence: Everything on agent37.app (exec on sandbox.agent37.app , instance and preview URLs) uses X-Agent37-Key , leaving Authorization available to the software you run.
  header: X-Agent37-Key
  how_to_obtain: Obtain an API key (e.g., sk_live_…) from the Agent 37 dashboard and set it as the X-Agent37-Key header.
  location: header
  name: X-Agent37-Key
  type: apiKey
slug: agent-37-authentication
source_filename: agent-37-authentication.yml
source_heading: Authentication Profile
source_url: https://www.agent37.com/docs/quickstart
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.agent37.com/docs/quickstart\nsources:\n- https://www.agent37.com/docs/quickstart\n- https://www.agent37.com/docs/agents-api/agent-quickstart\n- https://www.agent37.com/docs/agents-api/hermes-webhooks\ndescription: 'Agent 37 uses two authentication methods: a bearer token passed in the Authorization header for API calls, and an X‑Agent37‑Key\n  header for sandbox and preview URLs.'\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'api.agent37.com uses Authorization: Bearer .'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain an API key (e.g., sk_live_…) from the Agent 37 dashboard and use it as the bearer token.\n- type: apiKey\n  name: X-Agent37-Key\n  evidence: Everything on agent37.app (exec on sandbox.agent37.app , instance and preview URLs) uses X-Agent37-Key , leaving Authorization available\n    to the software you run.\n \
  \ location: header\n  header: X-Agent37-Key\n  how_to_obtain: Obtain an API key (e.g., sk_live_…) from the Agent 37 dashboard and set it as the X-Agent37-Key header.\ndocs: https://www.agent37.com/docs/quickstart\n"
source_yaml_url: https://artifacts.apis.io/agent-37/authentication/agent-37-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Sandbox
- Cloud
- Platform
- Automation
- Company
---
