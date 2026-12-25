---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mattering-ai-approvals-api-openapi.yml
  format: yaml
  label: Mattering Approvals API
  slug: mattering-ai-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-approvals-api-openapi.yml
- filename: mattering-ai-drafts-api-openapi.yml
  format: yaml
  label: Mattering Drafts API
  slug: mattering-ai-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-drafts-api-openapi.yml
- filename: mattering-ai-house-terms-api-openapi.yml
  format: yaml
  label: Mattering House Terms API
  slug: mattering-ai-house-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-house-terms-api-openapi.yml
- filename: mattering-ai-join-api-openapi.yml
  format: yaml
  label: Mattering Join API
  slug: mattering-ai-join-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-join-api-openapi.yml
- filename: mattering-ai-products-api-openapi.yml
  format: yaml
  label: Mattering Products API
  slug: mattering-ai-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-products-api-openapi.yml
- filename: mattering-ai-rules-api-openapi.yml
  format: yaml
  label: Mattering Rules API
  slug: mattering-ai-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-rules-api-openapi.yml
- filename: mattering-ai-sessions-api-openapi.yml
  format: yaml
  label: Mattering Sessions API
  slug: mattering-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-sessions-api-openapi.yml
- filename: mattering-ai-usage-api-openapi.yml
  format: yaml
  label: Mattering Usage API
  slug: mattering-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-usage-api-openapi.yml
- filename: mattering-ai-webhooks-api-openapi.yml
  format: yaml
  label: Mattering Webhooks API
  slug: mattering-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mattering-ai/openapi/mattering-ai-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Mattering Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mattering secures its APIs with http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Mattering
provider_slug: mattering-ai
scheme_count: 3
schemes:
- description: 'An integrator''s API key: mk_test_… or mk_live_…. Create and run sessions, see everything in its own, manage webhooks.'
  name: apiKey
  prefix: mk_test_ / mk_live_
  scheme: bearer
  sources:
  - openapi/mattering-ai-openapi.yml
  - https://github.com/Layer-Loop/mattering/blob/main/docs/api.md
  type: http
- description: A participant's token, issued on joining; bid, check in, disclose, cancel (negotiations), in its own session only.
  name: participantToken
  prefix: tok_
  scheme: bearer
  sources:
  - openapi/mattering-ai-openapi.yml
  - https://github.com/Layer-Loop/mattering/blob/main/docs/api.md
  type: http
- description: A company's setup key (Mattering Cloud), made on the console's API keys page with a scope (products, or house terms and rules). Reads house terms, products and rule sets and writes drafts for its people to approve; nothing else.
  env_var: MATTERING_SETUP_KEY
  name: setupKey
  prefix: mk_setup_test_
  scheme: bearer
  sources:
  - openapi/mattering-ai-openapi.yml
  - https://github.com/Layer-Loop/mattering/blob/main/docs/setting-up.md
  type: http
slug: mattering-ai-authentication
source_filename: mattering-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/Layer-Loop/mattering/blob/main/docs/api.md\ndocs: https://github.com/Layer-Loop/mattering/blob/main/docs/api.md#who-is-calling\nsummary:\n  types:\n  - http\n  note: All three schemes are HTTP bearer tokens distinguished by prefix. \"API keys are issued through Mattering's console, which is invite-only for now; there is no sign-up.\"\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  prefix: mk_test_ / mk_live_\n  description: 'An integrator''s API key: mk_test_… or mk_live_…. Create and run sessions, see everything in its own, manage webhooks.'\n  sources:\n  - openapi/mattering-ai-openapi.yml\n  - https://github.com/Layer-Loop/mattering/blob/main/docs/api.md\n- name: participantToken\n  type: http\n  scheme: bearer\n  prefix: tok_\n  description: A participant's token, issued on joining; bid, check in, disclose, cancel (negotiations), in its own session only.\n  sources:\n  - openapi/mattering-ai-openapi.yml\n\
  \  - https://github.com/Layer-Loop/mattering/blob/main/docs/api.md\n- name: setupKey\n  type: http\n  scheme: bearer\n  prefix: mk_setup_test_\n  description: A company's setup key (Mattering Cloud), made on the console's API keys page with a scope (products, or house terms and rules). Reads house terms, products and rule sets and writes drafts for its people to approve; nothing else.\n  env_var: MATTERING_SETUP_KEY\n  sources:\n  - openapi/mattering-ai-openapi.yml\n  - https://github.com/Layer-Loop/mattering/blob/main/docs/setting-up.md\nunauthenticated:\n  description: Anyone may join with an invitation (inv_…), ask what an invitation is for (GET /sessions/{id}/invitation?code=…), read a round's policy, and see what a session shows the public.\n"
source_yaml_url: https://artifacts.apis.io/mattering-ai/authentication/mattering-ai-authentication.yml
summary_line: http · 3 schemes
tags:
- Company
- AI Agents
- Agent Negotiation
- Agentic Commerce
- MCP
- Model Context Protocol
- Transparency Log
---
