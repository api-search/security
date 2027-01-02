---
anonymous_access: false
api_key_in: []
api_specs:
- filename: runpulse-com-batch-parse-api-openapi.yml
  format: yaml
  label: Pulse Batch parse API
  slug: runpulse-com-batch-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-batch-parse-api-openapi.yml
- filename: runpulse-com-eval-api-openapi.yml
  format: yaml
  label: Pulse Eval API
  slug: runpulse-com-eval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-eval-api-openapi.yml
- filename: runpulse-com-eval-datasets-api-openapi.yml
  format: yaml
  label: Pulse Eval datasets API
  slug: runpulse-com-eval-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-eval-datasets-api-openapi.yml
- filename: runpulse-com-eval-runs-api-openapi.yml
  format: yaml
  label: Pulse Eval runs API
  slug: runpulse-com-eval-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-eval-runs-api-openapi.yml
- filename: runpulse-com-form-api-openapi.yml
  format: yaml
  label: Pulse Form API
  slug: runpulse-com-form-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-form-api-openapi.yml
- filename: runpulse-com-jobs-api-openapi.yml
  format: yaml
  label: Pulse Jobs API
  slug: runpulse-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-jobs-api-openapi.yml
- filename: runpulse-com-organization-settings-api-openapi.yml
  format: yaml
  label: Pulse Organization settings API
  slug: runpulse-com-organization-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-organization-settings-api-openapi.yml
- filename: runpulse-com-parse-api-openapi.yml
  format: yaml
  label: Pulse Parse API
  slug: runpulse-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-parse-api-openapi.yml
- filename: runpulse-com-pipeline-api-openapi.yml
  format: yaml
  label: Pulse Pipeline API
  slug: runpulse-com-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-pipeline-api-openapi.yml
- filename: runpulse-com-results-api-openapi.yml
  format: yaml
  label: Pulse Results API
  slug: runpulse-com-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-results-api-openapi.yml
- filename: runpulse-com-schema-api-openapi.yml
  format: yaml
  label: Pulse Schema API
  slug: runpulse-com-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-schema-api-openapi.yml
- filename: runpulse-com-webhook-api-openapi.yml
  format: yaml
  label: Pulse Webhook API
  slug: runpulse-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-webhook-api-openapi.yml
- filename: runpulse-com-webhooks-api-openapi.yml
  format: yaml
  label: Pulse Webhooks API
  slug: runpulse-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-webhooks-api-openapi.yml
- filename: runpulse-com-charts-api-openapi.yml
  format: yaml
  label: Pulse Charts API
  slug: runpulse-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-charts-api-openapi.yml
- filename: runpulse-com-classify-api-openapi.yml
  format: yaml
  label: Pulse Classify API
  slug: runpulse-com-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-classify-api-openapi.yml
- filename: runpulse-com-extract-api-openapi.yml
  format: yaml
  label: Pulse Extract API
  slug: runpulse-com-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-extract-api-openapi.yml
- filename: runpulse-com-split-api-openapi.yml
  format: yaml
  label: Pulse Split API
  slug: runpulse-com-split-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-split-api-openapi.yml
- filename: runpulse-com-tables-api-openapi.yml
  format: yaml
  label: Pulse Tables API
  slug: runpulse-com-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-tables-api-openapi.yml
- filename: runpulse-com-usage-api-openapi.yml
  format: yaml
  label: Pulse Usage API
  slug: runpulse-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/runpulse-com/openapi/runpulse-com-usage-api-openapi.yml
auth_types: []
description: Pulse authenticates requests using an API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pulse Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pulse declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pulse
provider_slug: runpulse-com
scheme_count: 1
schemes:
- evidence: 'On every request, send your API key in the `x-api-key` header (or as `Authorization: Bearer <key>`)'
  header: x-api-key
  how_to_obtain: Create a key in the Pulse dashboard (platform.runpulse.com) and copy it.
  location: header
  name: API Key
  type: apiKey
slug: runpulse-com-authentication
source_filename: runpulse-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.runpulse.com/v2/authentication.md
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.runpulse.com/v2/authentication.md\nsources:\n- https://docs.runpulse.com/v2/authentication.md\n- https://docs.runpulse.com/errors/api-key-inactive.md\n- https://docs.runpulse.com/errors/payment-authentication-required.md\n- https://docs.runpulse.com/authentication.md\ndescription: Pulse authenticates requests using an API key.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'On every request, send your API key in the `x-api-key` header (or as `Authorization: Bearer <key>`)'\n  location: header\n  header: x-api-key\n  how_to_obtain: Create a key in the Pulse dashboard (platform.runpulse.com) and copy it.\nnote: The same API key can also be sent as a Bearer token in the Authorization header, but the primary documented method is the x-api-key header.\ndocs: https://docs.runpulse.com/v2/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/runpulse-com/authentication/runpulse-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Document Processing
- Document AI
- OCR
- Data Extraction
- Artificial Intelligence
- Unstructured Data
- Y Combinator
---
