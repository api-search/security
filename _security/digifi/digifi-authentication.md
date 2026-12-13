---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: digifi-application-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application API Methods API
  slug: digifi-application-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-api-methods-api-openapi.yml
- filename: digifi-application-communications-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application Communications API Methods API
  slug: digifi-application-communications-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-communications-api-methods-api-openapi.yml
- filename: digifi-application-documents-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application Documents API Methods API
  slug: digifi-application-documents-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-documents-api-methods-api-openapi.yml
- filename: digifi-application-notes-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application Notes API Methods API
  slug: digifi-application-notes-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-notes-api-methods-api-openapi.yml
- filename: digifi-application-tasks-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Application Tasks API Methods API
  slug: digifi-application-tasks-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-application-tasks-api-methods-api-openapi.yml
- filename: digifi-borrower-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Borrower API Methods API
  slug: digifi-borrower-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-borrower-api-methods-api-openapi.yml
- filename: digifi-borrower-portal-authentication-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Borrower Portal Authentication API Methods API
  slug: digifi-borrower-portal-authentication-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-borrower-portal-authentication-api-methods-api-openapi.yml
- filename: digifi-decisioning-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Decisioning API Methods API
  slug: digifi-decisioning-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-decisioning-api-methods-api-openapi.yml
- filename: digifi-docusign-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Docusign API Methods API
  slug: digifi-docusign-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-docusign-api-methods-api-openapi.yml
- filename: digifi-general-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi General API Methods API
  slug: digifi-general-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-general-api-methods-api-openapi.yml
- filename: digifi-integrations-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Integrations API Methods API
  slug: digifi-integrations-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-integrations-api-methods-api-openapi.yml
- filename: digifi-intermediary-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Intermediary API Methods API
  slug: digifi-intermediary-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-intermediary-api-methods-api-openapi.yml
- filename: digifi-intermediary-portal-authentication-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Intermediary Portal Authentication API Methods API
  slug: digifi-intermediary-portal-authentication-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-intermediary-portal-authentication-api-methods-api-openapi.yml
- filename: digifi-labels-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Labels API Methods API
  slug: digifi-labels-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-labels-api-methods-api-openapi.yml
- filename: digifi-loan-product-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Loan Product API Methods API
  slug: digifi-loan-product-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-loan-product-api-methods-api-openapi.yml
- filename: digifi-task-ai-agent-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Task AI Agent API Methods API
  slug: digifi-task-ai-agent-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-task-ai-agent-api-methods-api-openapi.yml
- filename: digifi-task-comments-api-methods-api-openapi.yml
  format: yaml
  label: DigiFi Task Comments API Methods API
  slug: digifi-task-comments-api-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-task-comments-api-methods-api-openapi.yml
- filename: digifi-webhooks-api-openapi.yml
  format: yaml
  label: DigiFi Webhooks API
  slug: digifi-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/digifi/openapi/digifi-webhooks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: DigiFi Authentication
name_suffix: Authentication
oauth_flows: []
overview: DigiFi secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: DigiFi
provider_slug: digifi
scheme_count: 1
schemes:
- in: header
  name: api-key
  parameter: api-key
  sources:
  - openapi/digifi-api-documentation-api-openapi.yml
  type: apiKey
slug: digifi-authentication
source_filename: digifi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: derived\nsource: openapi/digifi-api-documentation-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: api-key\n  type: apiKey\n  in: header\n  parameter: api-key\n  sources:\n  - openapi/digifi-api-documentation-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/digifi/authentication/digifi-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Loan Origination
- Account Opening
- Lending Platform
- No-Code Configuration
- Integration Marketplace
- AI Automation
- Security Compliance
---
