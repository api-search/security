---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: traces-event-api-openapi.yml
  format: yaml
  label: Traces Event API
  slug: traces-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traces/openapi/traces-event-api-openapi.yml
- filename: traces-health-api-openapi.yml
  format: yaml
  label: Traces Health API
  slug: traces-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/traces/openapi/traces-health-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Traces Authentication
name_suffix: Authentication
oauth_flows: []
overview: Traces secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Traces
provider_slug: traces
scheme_count: 2
schemes:
- applies_to: Advanced Event Understanding (k0.traces.cloud) and FAF API (faf.traces.cloud)
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/traces-event-processing-openapi.yml
  - https://docs.traces.cloud/faf-api/api
  type: apiKey
- applies_to: Counting API (counting.traces.cloud) and the Development Quickstart sample
  in: header
  name: TracesApiKeyHeader
  parameter: X-Traces-API-Key
  sources:
  - https://docs.traces.cloud/counting/counting-api
  - https://docs.traces.cloud/development-quickstart
  type: apiKey
slug: traces-authentication
source_filename: traces-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.traces.cloud/api-reference\ndocs: https://docs.traces.cloud/api-reference\nsee_also:\n- https://docs.traces.cloud/development-quickstart\n- https://docs.traces.cloud/advanced-event-understanding\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  applies_to: Advanced Event Understanding (k0.traces.cloud) and FAF API (faf.traces.cloud)\n  sources:\n  - openapi/traces-event-processing-openapi.yml\n  - https://docs.traces.cloud/faf-api/api\n- name: TracesApiKeyHeader\n  type: apiKey\n  in: header\n  parameter: X-Traces-API-Key\n  applies_to: Counting API (counting.traces.cloud) and the Development Quickstart sample\n  sources:\n  - https://docs.traces.cloud/counting/counting-api\n  - https://docs.traces.cloud/development-quickstart\nissuance: \"If you don’t have a valid API Key contact your Traces Account Manager.\"\nkey_environments:\
  \ \"There are separate keys for testing and production workloads.\"\ninvalid_key_response:\n  status: 401\n  body: '{\"code\": \"INVALID_API_KEY\", \"description\": \"API key was not recognized\"}'\nnote: No OAuth, scopes or self-service key management is documented; keys are issued by the account manager (or support@traces.ai per the Advanced Event Understanding page).\n"
source_yaml_url: https://artifacts.apis.io/traces/authentication/traces-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Artificial Intelligence
- Computer Vision
- Video Analytics
- Video Surveillance
- Physical Security
- False Alarm Filtering
---
