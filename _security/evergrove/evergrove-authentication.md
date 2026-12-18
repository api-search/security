---
anonymous_access: false
api_key_in: []
api_specs:
- filename: evergrove-analysis-api-openapi.yml
  format: yaml
  label: Evergrove Analysis API
  slug: evergrove-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-analysis-api-openapi.yml
- filename: evergrove-analysis-result-api-openapi.yml
  format: yaml
  label: Evergrove Analysis Result API
  slug: evergrove-analysis-result-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-analysis-result-api-openapi.yml
- filename: evergrove-annotations-api-openapi.yml
  format: yaml
  label: Evergrove Annotations API
  slug: evergrove-annotations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-annotations-api-openapi.yml
- filename: evergrove-annotations-by-analysis-result-id-api-openapi.yml
  format: yaml
  label: Evergrove Annotations By Analysis Result Id API
  slug: evergrove-annotations-by-analysis-result-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-annotations-by-analysis-result-id-api-openapi.yml
- filename: evergrove-callback-api-openapi.yml
  format: yaml
  label: Evergrove Callback API
  slug: evergrove-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-callback-api-openapi.yml
- filename: evergrove-error-categories-api-openapi.yml
  format: yaml
  label: Evergrove Error Categories API
  slug: evergrove-error-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-error-categories-api-openapi.yml
- filename: evergrove-health-api-openapi.yml
  format: yaml
  label: Evergrove Health API
  slug: evergrove-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-health-api-openapi.yml
- filename: evergrove-manual-call-batches-api-openapi.yml
  format: yaml
  label: Evergrove Manual Call Batches API
  slug: evergrove-manual-call-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-manual-call-batches-api-openapi.yml
- filename: evergrove-metrics-api-openapi.yml
  format: yaml
  label: Evergrove Metrics API
  slug: evergrove-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-metrics-api-openapi.yml
- filename: evergrove-presigned-download-url-api-openapi.yml
  format: yaml
  label: Evergrove Presigned Download Url API
  slug: evergrove-presigned-download-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-presigned-download-url-api-openapi.yml
- filename: evergrove-presigned-upload-url-api-openapi.yml
  format: yaml
  label: Evergrove Presigned Upload Url API
  slug: evergrove-presigned-upload-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-presigned-upload-url-api-openapi.yml
- filename: evergrove-process-api-openapi.yml
  format: yaml
  label: Evergrove Process API
  slug: evergrove-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-process-api-openapi.yml
- filename: evergrove-recordings-api-openapi.yml
  format: yaml
  label: Evergrove Recordings API
  slug: evergrove-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-recordings-api-openapi.yml
- filename: evergrove-retry-api-openapi.yml
  format: yaml
  label: Evergrove Retry API
  slug: evergrove-retry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-retry-api-openapi.yml
- filename: evergrove-scheduler-api-openapi.yml
  format: yaml
  label: Evergrove Scheduler API
  slug: evergrove-scheduler-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-scheduler-api-openapi.yml
- filename: evergrove-tasks-api-openapi.yml
  format: yaml
  label: Evergrove Tasks API
  slug: evergrove-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-tasks-api-openapi.yml
- filename: evergrove-transcripts-api-openapi.yml
  format: yaml
  label: Evergrove Transcripts API
  slug: evergrove-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-transcripts-api-openapi.yml
- filename: evergrove-webhooks-api-openapi.yml
  format: yaml
  label: Evergrove Webhooks API
  slug: evergrove-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evergrove/openapi/evergrove-webhooks-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Evergrove Authentication
name_suffix: Authentication
oauth_flows: []
overview: Evergrove secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Evergrove
provider_slug: evergrove
scheme_count: 2
schemes:
- description: API key issued by Evergrove Labs ("obtain an API key from Evergrove Labs"); no self-serve key issuance is documented. Keys are scoped to a tenant (403 "Check that your key has access to this tenant").
  header: 'Authorization: Bearer {API_KEY}'
  name: HTTPBearer
  rotation: You can set key rotation to quarterly, yearly, or another agreed cadence.
  scheme: bearer
  sources:
  - openapi/evergrove-openapi.yml
  - https://docs.evergrovelabs.com/quickstart-confirmation-calling-direct-api-integration-guide-3nvyv
  type: http
- name: HTTPBasic
  note: Declared in the OpenAPI securitySchemes only; the public docs never mention Basic auth.
  scheme: basic
  sources:
  - openapi/evergrove-openapi.yml
  type: http
slug: evergrove-authentication
source_filename: evergrove-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.evergrovelabs.com/quickstart-confirmation-calling-direct-api-integration-guide-3nvyv\ndocs: https://docs.evergrovelabs.com/call-jobs-api-t2bu6\nsummary:\n  types:\n  - http\n  documented: Bearer API key in the Authorization header on every request.\nschemes:\n- name: HTTPBearer\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer {API_KEY}'\n  description: API key issued by Evergrove Labs (\"obtain an API key from Evergrove Labs\"); no self-serve key issuance\n    is documented. Keys are scoped to a tenant (403 \"Check that your key has access to this tenant\").\n  rotation: You can set key rotation to quarterly, yearly, or another agreed cadence.\n  sources:\n  - openapi/evergrove-openapi.yml\n  - https://docs.evergrovelabs.com/quickstart-confirmation-calling-direct-api-integration-guide-3nvyv\n- name: HTTPBasic\n  type: http\n  scheme: basic\n  note: Declared in the OpenAPI securitySchemes only;\
  \ the public docs never mention Basic auth.\n  sources:\n  - openapi/evergrove-openapi.yml\ntenant_header:\n  name: X-Act-As-Tenant\n  note: Optional header parameter on most operations in the OpenAPI; not described in the public docs.\nerrors:\n- status: 401\n  meaning: Missing or invalid bearer token.\n- status: 403\n  meaning: Authorization failed. Check that your key has access to this tenant.\n- status: 503\n  meaning: '{\"detail\":\"Authentication unavailable.\"} -- retry later.'\n"
source_yaml_url: https://artifacts.apis.io/evergrove/authentication/evergrove-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Contact Center
- Workers Compensation
- Insurance
- Healthcare
- Voice
- Outbound Calling
- Y Combinator
---
