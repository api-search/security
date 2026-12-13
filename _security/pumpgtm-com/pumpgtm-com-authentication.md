---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pumpgtm-com-account-api-openapi.yml
  format: yaml
  label: PumpGTM Account API
  slug: pumpgtm-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-account-api-openapi.yml
- filename: pumpgtm-com-leads-api-openapi.yml
  format: yaml
  label: PumpGTM Leads API
  slug: pumpgtm-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-leads-api-openapi.yml
- filename: pumpgtm-com-manual-review-api-openapi.yml
  format: yaml
  label: PumpGTM Manual review API
  slug: pumpgtm-com-manual-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-manual-review-api-openapi.yml
- filename: pumpgtm-com-partner-api-openapi.yml
  format: yaml
  label: PumpGTM Partner API
  slug: pumpgtm-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-partner-api-openapi.yml
- filename: pumpgtm-com-people-search-api-openapi.yml
  format: yaml
  label: PumpGTM People search API
  slug: pumpgtm-com-people-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-people-search-api-openapi.yml
- filename: pumpgtm-com-plays-api-openapi.yml
  format: yaml
  label: PumpGTM Plays API
  slug: pumpgtm-com-plays-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-plays-api-openapi.yml
- filename: pumpgtm-com-replies-api-openapi.yml
  format: yaml
  label: PumpGTM Replies API
  slug: pumpgtm-com-replies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-replies-api-openapi.yml
- filename: pumpgtm-com-results-api-openapi.yml
  format: yaml
  label: PumpGTM Results API
  slug: pumpgtm-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-results-api-openapi.yml
- filename: pumpgtm-com-sequences-api-openapi.yml
  format: yaml
  label: PumpGTM Sequences API
  slug: pumpgtm-com-sequences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-sequences-api-openapi.yml
- filename: pumpgtm-com-webhooks-api-openapi.yml
  format: yaml
  label: PumpGTM Webhooks API
  slug: pumpgtm-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pumpgtm-com/openapi/pumpgtm-com-webhooks-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: PumpGTM Authentication
name_suffix: Authentication
oauth_flows: []
overview: PumpGTM declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: PumpGTM
provider_slug: pumpgtm-com
scheme_count: 2
schemes:
- evidence: 'Server: `https://mcp.pumpgtm.com/mcp`. Streamable HTTP, OAuth 2.1 with dynamic client registration.'
  how_to_obtain: Use the client’s sign‑in flow which opens PumpGTM in the browser and completes OAuth dynamically.
  name: OAuth 2.1
  type: oauth2
- evidence: 'Your own agent or an MCP SDK client sends the workspace key as an Authorization: Bearer header.'
  header: Authorization
  how_to_obtain: Copy the workspace key from the MCP page inside PumpGTM (https://app.pumpgtm.com/install-mcp).
  location: header
  name: Workspace key
  type: http-bearer
slug: pumpgtm-com-authentication
source_filename: pumpgtm-com-authentication.yml
source_heading: Authentication Profile
source_url: https://pumpgtm.com/agent-quickstart.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pumpgtm.com/agent-quickstart.md\nsources:\n- https://pumpgtm.com/agent-quickstart.md\n- https://app.pumpgtm.com/onboarding\n- https://pumpgtm.com/docs/quickstart\n- https://pumpgtm.com/markdown/pages/docs/quickstart.md\nschemes:\n- type: oauth2\n  name: OAuth 2.1\n  evidence: 'Server: `https://mcp.pumpgtm.com/mcp`. Streamable HTTP, OAuth 2.1 with dynamic client registration.'\n  how_to_obtain: Use the client’s sign‑in flow which opens PumpGTM in the browser and completes OAuth dynamically.\n- type: http-bearer\n  name: Workspace key\n  evidence: 'Your own agent or an MCP SDK client sends the workspace key as an Authorization: Bearer header.'\n  location: header\n  header: Authorization\n  how_to_obtain: Copy the workspace key from the MCP page inside PumpGTM (https://app.pumpgtm.com/install-mcp).\ndocs: https://pumpgtm.com/agent-quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/pumpgtm-com/authentication/pumpgtm-com-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Sales
- Outbound
- Startups
- Automation
---
