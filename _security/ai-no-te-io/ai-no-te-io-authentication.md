---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ai-no-te-io-end-users-api-openapi.yml
  format: yaml
  label: AINS Brain End users API
  slug: ai-no-te-io-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-end-users-api-openapi.yml
- filename: ai-no-te-io-memory-api-openapi.yml
  format: yaml
  label: AINS Brain Memory API
  slug: ai-no-te-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-memory-api-openapi.yml
- filename: ai-no-te-io-service-api-openapi.yml
  format: yaml
  label: AINS Brain Service API
  slug: ai-no-te-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-service-api-openapi.yml
- filename: ai-no-te-io-sharing-api-openapi.yml
  format: yaml
  label: AINS Brain Sharing API
  slug: ai-no-te-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-sharing-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AINS Brain Authentication
name_suffix: Authentication
oauth_flows: []
overview: AINS Brain secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: AINS Brain
provider_slug: ai-no-te-io
scheme_count: 1
schemes:
- description: 'Authorization: Bearer <your API key>'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/ai-no-te-io-openapi.yml
  type: http
slug: ai-no-te-io-authentication
source_filename: ai-no-te-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/ai-no-te-io-openapi.yml\n- https://dev-brain.ai-no-te.io/docs/api/ains-brain-api\n- https://dev-brain.ai-no-te.io/docs/errors\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Authorization: Bearer <your API key>'\n  sources:\n  - openapi/ai-no-te-io-openapi.yml\ndocs: https://dev-brain.ai-no-te.io/docs/api/ains-brain-api\nkey_prefixes:\n  test: ainsb_test_\n  live: ainsb_live_\nnotes:\n- Keys are issued in the console at https://dev-brain.ai-no-te.io/ ; read-only keys answer 403 read_only_key on writes.\n- 'Test keys reach the sandbox; every response carries AINS-Environment: live or sandbox.'\n- The MCP server reads the key from the AINS_BRAIN_API_KEY environment variable.\n"
source_yaml_url: https://artifacts.apis.io/ai-no-te-io/authentication/ai-no-te-io-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Artificial Intelligence
- Agents
- Memory
- MCP
- Long-Term Memory
- Privacy
- SDK
---
