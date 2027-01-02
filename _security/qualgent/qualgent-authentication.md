---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: qualgent-apps-api-openapi.yml
  format: yaml
  label: QualGent Apps API
  slug: qualgent-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-apps-api-openapi.yml
- filename: qualgent-bug-reports-api-openapi.yml
  format: yaml
  label: QualGent Bug Reports API
  slug: qualgent-bug-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-bug-reports-api-openapi.yml
- filename: qualgent-bugs-api-openapi.yml
  format: yaml
  label: QualGent Bugs API
  slug: qualgent-bugs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-bugs-api-openapi.yml
- filename: qualgent-categories-api-openapi.yml
  format: yaml
  label: QualGent Categories API
  slug: qualgent-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-categories-api-openapi.yml
- filename: qualgent-credentials-api-openapi.yml
  format: yaml
  label: QualGent Credentials API
  slug: qualgent-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-credentials-api-openapi.yml
- filename: qualgent-jobs-api-openapi.yml
  format: yaml
  label: QualGent Jobs API
  slug: qualgent-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-jobs-api-openapi.yml
- filename: qualgent-missions-api-openapi.yml
  format: yaml
  label: QualGent Missions API
  slug: qualgent-missions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-missions-api-openapi.yml
- filename: qualgent-system-api-openapi.yml
  format: yaml
  label: QualGent System API
  slug: qualgent-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-system-api-openapi.yml
- filename: qualgent-test-cases-api-openapi.yml
  format: yaml
  label: QualGent Test Cases API
  slug: qualgent-test-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-test-cases-api-openapi.yml
- filename: qualgent-test-runs-api-openapi.yml
  format: yaml
  label: QualGent Test Runs API
  slug: qualgent-test-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qualgent/openapi/qualgent-test-runs-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QualGent Authentication
name_suffix: Authentication
oauth_flows: []
overview: QualGent secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: QualGent
provider_slug: qualgent
scheme_count: 1
schemes:
- description: API key for authentication. Must start with 'qg_' prefix. Get your key from https://app.qualgent.ai/settings/api-keys
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/qualgent-openapi.yml
  type: apiKey
slug: qualgent-authentication
source_filename: qualgent-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- openapi/qualgent-openapi.yml\n- https://api.qualgent.ai/\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key for authentication. Must start with 'qg_' prefix. Get your key from https://app.qualgent.ai/settings/api-keys\n  sources:\n  - openapi/qualgent-openapi.yml\ndocs: https://api.qualgent.ai/\nkey_prefix: qg_\nkey_management: https://app.qualgent.ai/settings/api-keys\nrotation: Revoking a key takes effect within 30 seconds; new requests will return 401. For CI, prefer short-lived keys issued per pipeline over long-lived shared keys.\n"
source_yaml_url: https://artifacts.apis.io/qualgent/authentication/qualgent-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Mobile Testing
- Test Automation
- Quality Assurance
- Artificial Intelligence
- Computer Vision
- iOS
- Android
- Developer Tools
- MCP
---
