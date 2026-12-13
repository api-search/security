---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: startekenterprises-com-health-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Health API
  slug: startekenterprises-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-health-api-openapi.yml
- filename: startekenterprises-com-keys-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Keys API
  slug: startekenterprises-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-keys-api-openapi.yml
- filename: startekenterprises-com-mcp-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC MCP API
  slug: startekenterprises-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-mcp-api-openapi.yml
- filename: startekenterprises-com-receipts-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Receipts API
  slug: startekenterprises-com-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-receipts-api-openapi.yml
- filename: startekenterprises-com-refclaim-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Refclaim API
  slug: startekenterprises-com-refclaim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-refclaim-api-openapi.yml
- filename: startekenterprises-com-refcount-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Refcount API
  slug: startekenterprises-com-refcount-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-refcount-api-openapi.yml
- filename: startekenterprises-com-refstats-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Refstats API
  slug: startekenterprises-com-refstats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-refstats-api-openapi.yml
- filename: startekenterprises-com-scan-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Scan API
  slug: startekenterprises-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-scan-api-openapi.yml
- filename: startekenterprises-com-sensitivity-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Sensitivity API
  slug: startekenterprises-com-sensitivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-sensitivity-api-openapi.yml
- filename: startekenterprises-com-signup-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Signup API
  slug: startekenterprises-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-signup-api-openapi.yml
- filename: startekenterprises-com-subscribe-api-openapi.yml
  format: yaml
  label: StarTek Enterprise Solutions LLC Subscribe API
  slug: startekenterprises-com-subscribe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/startekenterprises-com/openapi/startekenterprises-com-subscribe-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: StarTek Enterprise Solutions LLC Authentication
name_suffix: Authentication
oauth_flows: []
overview: StarTek Enterprise Solutions LLC secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: StarTek Enterprise Solutions LLC
provider_slug: startekenterprises-com
scheme_count: 1
schemes:
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/agent-shield.yaml
  - openapi/startekenterprises-com-openapi.yaml
  type: apiKey
slug: startekenterprises-com-authentication
source_filename: startekenterprises-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/agent-shield.yaml, openapi/startekenterprises-com-openapi.yaml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/agent-shield.yaml\n  - openapi/startekenterprises-com-openapi.yaml\n"
source_yaml_url: https://artifacts.apis.io/startekenterprises-com/authentication/startekenterprises-com-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Artificial Intelligence
- Security
- Automation
- Enterprise
- Platform
---
