---
anonymous_access: false
api_key_in: []
api_specs:
- filename: terracotta-ai-openapi-generated.yml
  format: yaml
  label: Terracotta Public API
  slug: terracotta-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/terracotta-ai/openapi/_ae-authored/terracotta-ai-openapi-generated.yml
auth_types: []
description: Terracotta API authentication uses API keys that can be sent either as a Bearer token in the Authorization header (recommended) or as a raw key in the x‑api‑key header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Terracotta AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Terracotta AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Terracotta AI
provider_slug: terracotta-ai
scheme_count: 2
schemes:
- evidence: "Bearer Token (recommended):\ncurl -X POST https://api.tryterracotta.com/v1/tc/summary \\\n -H \"Authorization: Bearer tc_your_api_key_here\" \\"
  header: Authorization
  how_to_obtain: Create an organization API key in the Terracotta dashboard (API > Credentials) and copy the raw key.
  location: header
  name: Bearer Token
  type: http-bearer
- evidence: "x-api-key Header:\ncurl -X POST https://api.tryterracotta.com/v1/tc/summary \\\n -H \"x-api-key: tc_your_api_key_here\" \\"
  header: x-api-key
  how_to_obtain: Create an organization API key in the Terracotta dashboard (API > Credentials) and copy the raw key.
  location: header
  name: API Key
  type: apiKey
slug: terracotta-ai-authentication
source_filename: terracotta-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://tryterracotta.com/docs/api/authentication/
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://tryterracotta.com/docs/api/authentication/\nsources:\n- https://tryterracotta.com/docs/api/authentication/\n- https://tryterracotta.com/docs/api/schemas/#authentication\n- https://tryterracotta.com/docs/api/authentication/\n- https://tryterracotta.com/docs/api/schemas/\ndescription: Terracotta API authentication uses API keys that can be sent either as a Bearer token in the Authorization header (recommended) or as a raw key in the x‑api‑key header.\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: \"Bearer Token (recommended):\\ncurl -X POST https://api.tryterracotta.com/v1/tc/summary \\\\\\n -H \\\"Authorization: Bearer tc_your_api_key_here\\\" \\\\\"\n  location: header\n  header: Authorization\n  how_to_obtain: Create an organization API key in the Terracotta dashboard (API > Credentials) and copy the raw key.\n- type: apiKey\n  name: API Key\n  evidence:\
  \ \"x-api-key Header:\\ncurl -X POST https://api.tryterracotta.com/v1/tc/summary \\\\\\n -H \\\"x-api-key: tc_your_api_key_here\\\" \\\\\"\n  location: header\n  header: x-api-key\n  how_to_obtain: Create an organization API key in the Terracotta dashboard (API > Credentials) and copy the raw key.\nnote: No OAuth2 flows, client credentials, or other authentication mechanisms are documented on the referenced pages.\ndocs: https://tryterracotta.com/docs/api/authentication/\nkey_prefix:\n  documented:\n  - tc_\n  - tc_live_\n  evidence: '\"apiKey\": \"tc_live_abc123...\"'\nkey_management:\n  docs: https://tryterracotta.com/docs/api/authentication/\n  operations:\n  - get_v1_api_keys\n  - post_v1_api_keys\n  - delete_v1_api_keys_keyid\n  expiration: Optional expiration date per key\nerrors:\n- status: 401\n  meaning: Missing, invalid, or expired API key\n- status: 403\n  meaning: Key is valid but organization subscription is inactive\n"
source_yaml_url: https://artifacts.apis.io/terracotta-ai/authentication/terracotta-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Infrastructure as Code
- Terraform
- Kubernetes
- DevOps
- Cloud Cost Management
- Security
- Artificial Intelligence
- Code Review
---
