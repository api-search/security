---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: XEVITY Authentication
name_suffix: Authentication
oauth_flows: []
overview: XEVITY declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: XEVITY
provider_slug: xevity-infra-dev
scheme_count: 1
schemes:
- applies_to:
  - https://xevity-infra.dev/mcp
  - https://xevity-infra.dev/ucp/mcp
  - https://xevity-infra.dev/a2a
  evidence: 'capability manifest: discovery {price: free, authentication: none}'
  name: anonymous discovery
  type: none
slug: xevity-infra-dev-authentication
source_filename: xevity-infra-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://xevity-infra.dev/.well-known/xevity-capabilities.json\ndocs: https://xevity-infra.dev/company-dossier/\nsummary: Discovery, capability negotiation and schema inspection need no authentication; paid execution is gated\n  by a Stripe-hosted EUR 49 checkout with provider-verified entitlement rather than an API credential.\nschemes:\n- type: none\n  name: anonymous discovery\n  applies_to:\n  - https://xevity-infra.dev/mcp\n  - https://xevity-infra.dev/ucp/mcp\n  - https://xevity-infra.dev/a2a\n  evidence: 'capability manifest: discovery {price: free, authentication: none}'\n"
source_yaml_url: https://artifacts.apis.io/xevity-infra-dev/authentication/xevity-infra-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Company Intelligence
- Competitive Intelligence
- Market Research
- MCP
- A2A
- Agents
- Sales Intelligence
---
