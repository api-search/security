---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: agentpassport-getingeniousai-com-lookup-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Lookup API
  slug: agentpassport-getingeniousai-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-lookup-api-openapi.yml
- filename: agentpassport-getingeniousai-com-passports-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Passports API
  slug: agentpassport-getingeniousai-com-passports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-passports-api-openapi.yml
- filename: agentpassport-getingeniousai-com-reports-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Reports API
  slug: agentpassport-getingeniousai-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-reports-api-openapi.yml
- filename: agentpassport-getingeniousai-com-usage-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Usage API
  slug: agentpassport-getingeniousai-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-usage-api-openapi.yml
- filename: agentpassport-getingeniousai-com-verify-api-openapi.yml
  format: yaml
  label: Agent Passport (Ingenious AI) Verify API
  slug: agentpassport-getingeniousai-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agentpassport-getingeniousai-com/openapi/agentpassport-getingeniousai-com-verify-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Agent Passport (Ingenious AI) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Agent Passport (Ingenious AI) secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Agent Passport (Ingenious AI)
provider_slug: agentpassport-getingeniousai-com
scheme_count: 1
schemes:
- description: API key sent in the X-API-Key header. Keys are issued in the platform dashboard; gated operations return 401 without a valid key.
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/agentpassport-getingeniousai-com-openapi.json
  type: apiKey
slug: agentpassport-getingeniousai-com-authentication
source_filename: agentpassport-getingeniousai-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: derived\nsource: openapi/agentpassport-getingeniousai-com-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: API key sent in the X-API-Key header. Keys are issued in the platform dashboard;\n    gated operations return 401 without a valid key.\n  sources:\n  - openapi/agentpassport-getingeniousai-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/agentpassport-getingeniousai-com/authentication/agentpassport-getingeniousai-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Artificial Intelligence
- Identity
- Registry
- Verification
---
