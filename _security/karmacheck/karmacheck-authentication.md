---
anonymous_access: false
api_key_in: []
api_specs:
- filename: karmacheck-authentication-api-openapi.yml
  format: yaml
  label: KarmaCheck Authentication API
  slug: karmacheck-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-authentication-api-openapi.yml
- filename: karmacheck-candidate-onboarding-api-openapi.yml
  format: yaml
  label: KarmaCheck Candidate onboarding API
  slug: karmacheck-candidate-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-candidate-onboarding-api-openapi.yml
- filename: karmacheck-case-api-openapi.yml
  format: yaml
  label: KarmaCheck Case API
  slug: karmacheck-case-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-case-api-openapi.yml
- filename: karmacheck-cases-api-openapi.yml
  format: yaml
  label: KarmaCheck Cases API
  slug: karmacheck-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-cases-api-openapi.yml
- filename: karmacheck-packages-api-openapi.yml
  format: yaml
  label: KarmaCheck Packages API
  slug: karmacheck-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-packages-api-openapi.yml
- filename: karmacheck-secure-documents-api-openapi.yml
  format: yaml
  label: KarmaCheck Secure documents API
  slug: karmacheck-secure-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-secure-documents-api-openapi.yml
- filename: karmacheck-services-api-openapi.yml
  format: yaml
  label: KarmaCheck Services API
  slug: karmacheck-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-services-api-openapi.yml
- filename: karmacheck-users-api-openapi.yml
  format: yaml
  label: KarmaCheck Users API
  slug: karmacheck-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-users-api-openapi.yml
- filename: karmacheck-verification-book-api-openapi.yml
  format: yaml
  label: KarmaCheck Verification Book API
  slug: karmacheck-verification-book-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/karmacheck/openapi/karmacheck-verification-book-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: KarmaCheck Authentication
name_suffix: Authentication
oauth_flows: []
overview: KarmaCheck secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: KarmaCheck
provider_slug: karmacheck
scheme_count: 1
schemes:
- bearerFormat: JWT
  header: 'Authorization: Bearer AUTHENTICATION_TOKEN'
  name: JWT
  scheme: bearer
  sources:
  - openapi/karmacheck-authentication-api-openapi.yml
  - https://developer.karmacheck.com/background-check-api/overview/api/authentication.md
  type: http
slug: karmacheck-authentication
source_filename: karmacheck-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developer.karmacheck.com/background-check-api/overview/api/authentication.md\ndocs: https://developer.karmacheck.com/background-check-api/overview/api/authentication\nsummary:\n  types:\n  - http\n  flow: API key + client access token exchanged for a JWT bearer token\nschemes:\n- name: JWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  header: 'Authorization: Bearer AUTHENTICATION_TOKEN'\n  sources:\n  - openapi/karmacheck-authentication-api-openapi.yml\n  - https://developer.karmacheck.com/background-check-api/overview/api/authentication.md\ntoken_issuance:\n  endpoint: POST /auth/api\n  request_fields:\n  - apiKey\n  - clientAccessToken\n  response_field: token\n  docs: https://developer.karmacheck.com/api-reference/authentication/authenticate-api-client\n  provisioning: To create an authentication token, you need to first contact KarmaCheck to enable API\n    access\n  provisioning_docs: https://developer.karmacheck.com/background-check-api/overview/customer-integration\n\
  token_lifetime: Authentication tokens do not expire. However, tokens can be invalidated in order to revoke\n  access to other API calls.\noauth2: false\nscopes: none documented\nnote: Read from the docs only; no authentication endpoint was called (probe-safety rule).\n"
source_yaml_url: https://artifacts.apis.io/karmacheck/authentication/karmacheck-authentication.yml
summary_line: http · 1 scheme
tags:
- Background Checks
- Employment Screening
- Identity Verification
- Credential Verification
- Motor Vehicle Records
- Occupational Health Screening
- Drug Screening
- Human Resources
- Staffing
- Healthcare
- Compliance
- FCRA
- Adjudication
- Webhook
- MCP Server
- Agent-Native
---
