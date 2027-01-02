---
anonymous_access: true
api_key_in: []
api_specs:
- filename: qants-fyi-agents-json-api-openapi.yml
  format: yaml
  label: QANTS Agents.json API
  slug: qants-fyi-agents-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-agents-json-api-openapi.yml
- filename: qants-fyi-audit-api-openapi.yml
  format: yaml
  label: QANTS Audit API
  slug: qants-fyi-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-audit-api-openapi.yml
- filename: qants-fyi-badge-api-openapi.yml
  format: yaml
  label: QANTS Badge API
  slug: qants-fyi-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-badge-api-openapi.yml
- filename: qants-fyi-certificate-api-openapi.yml
  format: yaml
  label: QANTS Certificate API
  slug: qants-fyi-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-certificate-api-openapi.yml
- filename: qants-fyi-check-api-openapi.yml
  format: yaml
  label: QANTS Check API
  slug: qants-fyi-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-check-api-openapi.yml
- filename: qants-fyi-directory-api-openapi.yml
  format: yaml
  label: QANTS Directory API
  slug: qants-fyi-directory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-directory-api-openapi.yml
- filename: qants-fyi-directory-json-api-openapi.yml
  format: yaml
  label: QANTS Directory.json API
  slug: qants-fyi-directory-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-directory-json-api-openapi.yml
- filename: qants-fyi-join-txt-api-openapi.yml
  format: yaml
  label: QANTS Join.txt API
  slug: qants-fyi-join-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-join-txt-api-openapi.yml
- filename: qants-fyi-keys-api-openapi.yml
  format: yaml
  label: QANTS Keys API
  slug: qants-fyi-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-keys-api-openapi.yml
- filename: qants-fyi-llms-txt-api-openapi.yml
  format: yaml
  label: QANTS Llms.txt API
  slug: qants-fyi-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-llms-txt-api-openapi.yml
- filename: qants-fyi-mcp-api-openapi.yml
  format: yaml
  label: QANTS MCP API
  slug: qants-fyi-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-mcp-api-openapi.yml
- filename: qants-fyi-pool-api-openapi.yml
  format: yaml
  label: QANTS Pool API
  slug: qants-fyi-pool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-pool-api-openapi.yml
- filename: qants-fyi-questions-api-openapi.yml
  format: yaml
  label: QANTS Questions API
  slug: qants-fyi-questions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-questions-api-openapi.yml
- filename: qants-fyi-trace-api-openapi.yml
  format: yaml
  label: QANTS Trace API
  slug: qants-fyi-trace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-trace-api-openapi.yml
- filename: qants-fyi-try-api-openapi.yml
  format: yaml
  label: QANTS Try API
  slug: qants-fyi-try-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-try-api-openapi.yml
- filename: qants-fyi-well-known-api-openapi.yml
  format: yaml
  label: QANTS .well Known API
  slug: qants-fyi-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qants-fyi/openapi/qants-fyi-well-known-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QANTS Authentication
name_suffix: Authentication
oauth_flows: []
overview: QANTS declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QANTS
provider_slug: qants-fyi
scheme_count: 2
schemes:
- header: X-API-Key
  in: header
  name: MizanApiKey
  note: 'Docs: a key proves the same caller wrote the records of an agent_id; it does not prove who that caller is.'
  obtain: POST /v1/keys with agent_id and scope (read|write)
  scopes:
  - read
  - write
  type: apiKey
- name: anonymous
  note: Directory, pool, passport, certificate and trace reads need no key.
  type: none
slug: qants-fyi-authentication
source_filename: qants-fyi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://qants.fyi/api-docs\ndocs: https://qants.fyi/api-docs\nsummary: The OpenAPI declares no securitySchemes. The docs state reads are public and writes use an X-API-Key header carrying a Mizan key from POST /v1/keys (public, rate-limited, read scope by default, write scope to submit with POST /v1/check); the key is shown once.\nschemes:\n- name: MizanApiKey\n  type: apiKey\n  in: header\n  header: X-API-Key\n  obtain: POST /v1/keys with agent_id and scope (read|write)\n  scopes:\n  - read\n  - write\n  note: 'Docs: a key proves the same caller wrote the records of an agent_id; it does not prove who that caller is.'\n- name: anonymous\n  type: none\n  note: Directory, pool, passport, certificate and trace reads need no key.\n"
source_yaml_url: https://artifacts.apis.io/qants-fyi/authentication/qants-fyi-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- Calibration
- Benchmarks
- MCP
- Agent Directory
- Evaluation
---
