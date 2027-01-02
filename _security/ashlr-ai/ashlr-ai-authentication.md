---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ashlr-ai-openapi-generated.yml
  format: yaml
  label: Ashlr Plugin Pro API
  slug: ashlr-plugin-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ashlr-ai/openapi/_ae-authored/ashlr-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ashlr.AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ashlr.AI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ashlr.AI
provider_slug: ashlr-ai
scheme_count: 1
schemes:
- description: All API calls use the ASHLR_PRO_TOKEN as a Bearer token. Tokens are obtained by signing in (GitHub or email magic link) via /ashlr-upgrade or plugin.ashlr.ai/pricing.
  name: ASHLR_PRO_TOKEN
  scheme: bearer
  type: http
slug: ashlr-ai-authentication
source_filename: ashlr-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Ashlr Plugin Pro API authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://plugin.ashlr.ai/docs/pro/backend\ndocs: https://plugin.ashlr.ai/docs/pro/setup\nschemes:\n- type: http\n  scheme: bearer\n  name: ASHLR_PRO_TOKEN\n  description: All API calls use the ASHLR_PRO_TOKEN as a Bearer token. Tokens are obtained by signing in (GitHub or email magic link) via /ashlr-upgrade or plugin.ashlr.ai/pricing.\ntoken_sources:\n- ASHLR_PRO_TOKEN environment variable\n- OS keychain / ~/.ashlr/env\n- ~/.ashlr/pro-token\nnote: Per the server README route table, /stats/sync carries the token in the body, /metrics uses IP allow-list or Basic Auth, and /billing/webhook verifies Stripe-Signature.\n"
source_yaml_url: https://artifacts.apis.io/ashlr-ai/authentication/ashlr-ai-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Forward Deployed Engineering
- AI Agents
- Developer Tools
- MCP
- Coding Agents
- Open Source
---
