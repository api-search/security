---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Decisional Authentication
name_suffix: Authentication
oauth_flows: []
overview: Decisional declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Decisional
provider_slug: decisional-ai
scheme_count: 2
schemes:
- description: 'The docs show agents triggered with `curl -X POST https://api.decisional.com/v1/agents/{agent_id}/run -H "Authorization: Bearer YOUR_API_KEY"`; the glossary says an API key "grant[s] full access to your workspace". API access is enabled on request ("Contact support if you need API access enabled for your workspace.").'
  name: API key (Bearer)
  scheme: bearer
  sources:
  - https://docs.decisional.com/reference/faq
  - https://docs.decisional.com/guides/agents
  - https://docs.decisional.com/reference/glossary
  type: http
- description: The @decisional/cli authenticates with a Decisional token (prefix dex_) created in the browser or via `decisional auth tokens create`; non-interactive use via `--token` or DECISIONAL_TOKEN.
  name: CLI API token
  scheme: bearer
  sources:
  - https://www.npmjs.com/package/@decisional/cli
  type: http
slug: decisional-ai-authentication
source_filename: decisional-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://docs.decisional.com/reference/faq\ndocs: https://docs.decisional.com/reference/faq\nname: Decisional authentication\nschemes:\n- type: http\n  scheme: bearer\n  name: API key (Bearer)\n  description: 'The docs show agents triggered with `curl -X POST https://api.decisional.com/v1/agents/{agent_id}/run -H \"Authorization: Bearer YOUR_API_KEY\"`; the glossary says an API key \"grant[s] full access to your workspace\". API access is enabled on request (\"Contact support if you need API access enabled for your workspace.\").'\n  sources:\n  - https://docs.decisional.com/reference/faq\n  - https://docs.decisional.com/guides/agents\n  - https://docs.decisional.com/reference/glossary\n- type: http\n  scheme: bearer\n  name: CLI API token\n  description: The @decisional/cli authenticates with a Decisional token (prefix dex_) created in the browser or via `decisional auth tokens create`; non-interactive use via `--token` or\
  \ DECISIONAL_TOKEN.\n  sources:\n  - https://www.npmjs.com/package/@decisional/cli\nsso:\n  plan: Enterprise\n  text: SSO & advanced permissions\n  source: https://www.decisional.com/pricing\nconnected_app_credentials: Connected-app OAuth tokens and credentials are maintained by Composio (Decisional's integrations provider); credentials Decisional stores directly are encrypted at rest with AES-256-GCM (https://docs.decisional.com/security, https://docs.decisional.com/guides/credentials).\nnote: No OpenAPI contract is published, so the scheme list is taken from documentation examples only; no OAuth scopes are documented for the Decisional API itself.\n"
source_yaml_url: https://artifacts.apis.io/decisional-ai/authentication/decisional-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Workflow Automation
- Back Office
- Construction
- Integrations
---
