---
anonymous_access: false
api_key_in: []
api_specs:
- filename: fourthline-aml-api-openapi.yml
  format: yaml
  label: AML API
  slug: aml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-aml-api-openapi.yml
- filename: fourthline-webhooks-api-openapi.yml
  format: yaml
  label: Webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-webhooks-api-openapi.yml
- filename: fourthline-authentication-api-openapi.yml
  format: yaml
  label: Fourthline Authentication API
  slug: fourthline-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-authentication-api-openapi.yml
- filename: fourthline-client-data-documents-api-openapi.yml
  format: yaml
  label: Fourthline Client Data & Documents API
  slug: fourthline-client-data-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-client-data-documents-api-openapi.yml
- filename: fourthline-qualified-electronic-signature-api-openapi.yml
  format: yaml
  label: Fourthline Qualified Electronic Signature API
  slug: fourthline-qualified-electronic-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-qualified-electronic-signature-api-openapi.yml
- filename: fourthline-reports-api-openapi.yml
  format: yaml
  label: Fourthline Reports API
  slug: fourthline-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-reports-api-openapi.yml
- filename: fourthline-screening-monitoring-api-openapi.yml
  format: yaml
  label: Fourthline Screening & Monitoring API
  slug: fourthline-screening-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-screening-monitoring-api-openapi.yml
- filename: fourthline-sensitivity-list-api-openapi.yml
  format: yaml
  label: Fourthline Sensitivity List API
  slug: fourthline-sensitivity-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-sensitivity-list-api-openapi.yml
- filename: fourthline-statuses-api-openapi.yml
  format: yaml
  label: Fourthline Statuses API
  slug: fourthline-statuses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-statuses-api-openapi.yml
- filename: fourthline-test-outcome-api-openapi.yml
  format: yaml
  label: Fourthline Test Outcome API
  slug: fourthline-test-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-test-outcome-api-openapi.yml
- filename: fourthline-workflow-execution-api-openapi.yml
  format: yaml
  label: Fourthline Workflow Execution API
  slug: fourthline-workflow-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-workflow-execution-api-openapi.yml
- filename: fourthline-workflow-setup-api-openapi.yml
  format: yaml
  label: Fourthline Workflow Setup API
  slug: fourthline-workflow-setup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fourthline/openapi/fourthline-workflow-setup-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Fourthline Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Fourthline secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Fourthline
provider_slug: fourthline
scheme_count: 1
schemes:
- flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://example.com/token
  name: sec0
  sources:
  - openapi/fourthline-webhooks-api-openapi.yml
  type: oauth2
slug: fourthline-authentication
source_filename: fourthline-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: derived\nsource: openapi/fourthline-webhooks-api-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: sec0\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://example.com/token\n    scopes: 0\n  sources:\n  - openapi/fourthline-webhooks-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/fourthline/authentication/fourthline-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Identity
- Verification
- KYC
- AML
- Fintech
---
