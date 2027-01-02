---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: managemy-actionlog-api-openapi.yml
  format: yaml
  label: Managemy Action Log API
  slug: managemy-actionlog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-actionlog-api-openapi.yml
- filename: managemy-agency-api-openapi.yml
  format: yaml
  label: Managemy Agency API
  slug: managemy-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-agency-api-openapi.yml
- filename: managemy-app-api-openapi.yml
  format: yaml
  label: Managemy App API
  slug: managemy-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-app-api-openapi.yml
- filename: managemy-claim-api-openapi.yml
  format: yaml
  label: Managemy Claim API
  slug: managemy-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-claim-api-openapi.yml
- filename: managemy-config-api-openapi.yml
  format: yaml
  label: Managemy Config API
  slug: managemy-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-config-api-openapi.yml
- filename: managemy-customer-api-openapi.yml
  format: yaml
  label: Managemy Customer API
  slug: managemy-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-customer-api-openapi.yml
- filename: managemy-customeramend-api-openapi.yml
  format: yaml
  label: Managemy Customer Amend API
  slug: managemy-customeramend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-customeramend-api-openapi.yml
- filename: managemy-document-api-openapi.yml
  format: yaml
  label: Managemy Document API
  slug: managemy-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-document-api-openapi.yml
- filename: managemy-file-api-openapi.yml
  format: yaml
  label: Managemy File API
  slug: managemy-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-file-api-openapi.yml
- filename: managemy-message-api-openapi.yml
  format: yaml
  label: Managemy Message API
  slug: managemy-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-message-api-openapi.yml
- filename: managemy-payment-api-openapi.yml
  format: yaml
  label: Managemy Payment API
  slug: managemy-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-payment-api-openapi.yml
- filename: managemy-policy-api-openapi.yml
  format: yaml
  label: Managemy Policy API
  slug: managemy-policy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-policy-api-openapi.yml
- filename: managemy-policyamend-api-openapi.yml
  format: yaml
  label: Managemy Policy Amend API
  slug: managemy-policyamend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-policyamend-api-openapi.yml
- filename: managemy-quote-api-openapi.yml
  format: yaml
  label: Managemy Quote API
  slug: managemy-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-quote-api-openapi.yml
- filename: managemy-task-api-openapi.yml
  format: yaml
  label: Managemy Task API
  slug: managemy-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-task-api-openapi.yml
- filename: managemy-workspaceuser-api-openapi.yml
  format: yaml
  label: Managemy Workspace User API
  slug: managemy-workspaceuser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/managemy/openapi/managemy-workspaceuser-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Managemy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Managemy secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Managemy
provider_slug: managemy
scheme_count: 1
schemes:
- description: Please insert API Client Token
  in: header
  name: Token
  parameter: Authorization
  sources:
  - openapi/managemy-openapi.json
  type: apiKey
slug: managemy-authentication
source_filename: managemy-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: derived\nsource: openapi/managemy-openapi.json\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: Token\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Please insert API Client Token\n  sources:\n  - openapi/managemy-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/managemy/authentication/managemy-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Insurance
- Carrier
- Software-as-a-Service
- Analytics
- Marketing
- Customer Experience
---
