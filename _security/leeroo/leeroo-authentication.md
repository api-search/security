---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Leeroo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Leeroo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Leeroo
provider_slug: leeroo
scheme_count: 1
schemes:
- applies_to: Leeroopedia hosted MCP server (gates block)
  endpoint_template: https://mcp.leeroopedia.com/mcp?token={LEEROOPEDIA_API_KEY}
  env_var: LEEROOPEDIA_API_KEY
  evidence: 'Configuration reference gates block: url "https://mcp.leeroopedia.com/mcp?token={LEEROOPEDIA_API_KEY}"; "A `{VAR}` placeholder is filled from the gate''s required environment variable when a session launches, so the key rides on the URL"; installation page shows LEEROOPEDIA_API_KEY=kpsk_...'
  in: query
  key_prefix: kpsk_
  name: leeroopedia_api_key
  obtain: https://app.leeroopedia.com/dashboard
  parameter: token
  type: apiKey
slug: leeroo-authentication
source_filename: leeroo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: searched\nsource: https://docs.leeroo.com/docs/reference/configuration.md\ndocs: https://docs.leeroo.com/docs/installation\nnote: Kapso is a local Python library and CLI, not a hosted HTTP API, so it has no securitySchemes of its own. The only Leeroo-side credential the docs describe is the Leeroopedia key for the hosted Leeroopedia MCP gate; model-provider credentials belong to the coding-agent CLIs and third-party SDKs.\nschemes:\n- name: leeroopedia_api_key\n  type: apiKey\n  in: query\n  parameter: token\n  applies_to: Leeroopedia hosted MCP server (gates block)\n  endpoint_template: https://mcp.leeroopedia.com/mcp?token={LEEROOPEDIA_API_KEY}\n  env_var: LEEROOPEDIA_API_KEY\n  key_prefix: kpsk_\n  obtain: https://app.leeroopedia.com/dashboard\n  evidence: 'Configuration reference gates block: url \"https://mcp.leeroopedia.com/mcp?token={LEEROOPEDIA_API_KEY}\"; \"A `{VAR}` placeholder is filled from the gate''s required environment variable\
  \ when a session launches, so the key rides on the URL\"; installation page shows LEEROOPEDIA_API_KEY=kpsk_...'\nthird_party_credentials:\n- ANTHROPIC_API_KEY (claude_code host auth_mode api_key; oauth uses the CLI's stored login; bedrock uses Amazon Bedrock)\n- OPENAI_API_KEY (embeddings only, optional)\n"
source_yaml_url: https://artifacts.apis.io/leeroo/authentication/leeroo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- AI Agents
- Enterprise Data
- Machine Learning
- Open Source
- CLI
- Y Combinator
---
