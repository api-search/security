---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sproutsolutions-authorization-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Authorization Service API
  slug: sproutsolutions-authorization-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-authorization-service-api-openapi.yml
- filename: sproutsolutions-full-access-api-employee-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Full-Access API / Employee Service API
  slug: sproutsolutions-full-access-api-employee-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-full-access-api-employee-service-api-openapi.yml
- filename: sproutsolutions-full-access-api-hr-general-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Full-Access API / Hr General Service API
  slug: sproutsolutions-full-access-api-hr-general-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-full-access-api-hr-general-service-api-openapi.yml
- filename: sproutsolutions-full-access-api-payroll-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Full-Access API / Payroll Service API
  slug: sproutsolutions-full-access-api-payroll-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-full-access-api-payroll-service-api-openapi.yml
- filename: sproutsolutions-full-access-api-time-and-attendance-service-api-openapi.yml
  format: yaml
  label: Sprout Solutions Full-Access API / Time and Attendance Service API
  slug: sproutsolutions-full-access-api-time-and-attendance-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-full-access-api-time-and-attendance-service-api-openapi.yml
- filename: sproutsolutions-restricted-access-api-employee-service-developer-gateway-api-openapi.yml
  format: yaml
  label: Sprout Solutions Restricted Access API / Employee Service Developer Gateway API
  slug: sproutsolutions-restricted-access-api-employee-service-developer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-restricted-access-api-employee-service-developer-gateway-api-openapi.yml
- filename: sproutsolutions-restricted-access-api-hr-general-service-developer-gateway-api-openapi.yml
  format: yaml
  label: Sprout Solutions Restricted Access API / Hr General Service Developer Gateway API
  slug: sproutsolutions-restricted-access-api-hr-general-service-developer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-restricted-access-api-hr-general-service-developer-gateway-api-openapi.yml
- filename: sproutsolutions-restricted-access-api-payroll-service-developer-gateway-api-openapi.yml
  format: yaml
  label: Sprout Solutions Restricted Access API / Payroll Service Developer Gateway API
  slug: sproutsolutions-restricted-access-api-payroll-service-developer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-restricted-access-api-payroll-service-developer-gateway-api-openapi.yml
- filename: sproutsolutions-restricted-access-api-time-and-attendance-service-developer-gateway-api-openapi.yml
  format: yaml
  label: Sprout Solutions Restricted Access API / Time and Attendance Service Developer Gateway API
  slug: sproutsolutions-restricted-access-api-time-and-attendance-service-developer-gateway-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sproutsolutions/openapi/sproutsolutions-restricted-access-api-time-and-attendance-service-developer-gateway-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Sprout Solutions Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sprout Solutions secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Sprout Solutions
provider_slug: sproutsolutions
scheme_count: 3
schemes:
- in: header
  name: subscriptionKey
  parameter: Ocp-Apim-Subscription-Key
  sources:
  - openapi/sproutsolutions-openapi.yml
  type: apiKey
- name: bearerAuth
  scheme: bearer
  sources:
  - openapi/sproutsolutions-openapi.yml
  type: http
- description: 'Sprout Authorization Service issues OAuth 2.0 tokens. Token types: HR Client Access Token (system-to-system for Full-Access HR APIs, valid 1 hour / 3,600 seconds); Client Access Token (Payroll and Restricted-Access APIs, valid 15 minutes / 900 seconds); HR User Access Token (user-level, "deprecated — avoid use in new integrations").'
  flows:
  - client_credentials
  - password (HR User Access Token, deprecated)
  name: sproutAuthorizationService
  sources:
  - https://api-docs.sprout.ph/
  token_endpoints:
  - /auth/connect/token
  - /auth/token
  type: oauth2
slug: sproutsolutions-authentication
source_filename: sproutsolutions-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://api-docs.sprout.ph/\n- https://developers.sprout.ph/developers/getting-started\n- https://developers.sprout.ph/partners/getting-started\n- openapi/sproutsolutions-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: subscriptionKey\n  type: apiKey\n  in: header\n  parameter: Ocp-Apim-Subscription-Key\n  sources:\n  - openapi/sproutsolutions-openapi.yml\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/sproutsolutions-openapi.yml\n- name: sproutAuthorizationService\n  type: oauth2\n  flows:\n  - client_credentials\n  - password (HR User Access Token, deprecated)\n  token_endpoints:\n  - /auth/connect/token\n  - /auth/token\n  description: 'Sprout Authorization Service issues OAuth 2.0 tokens. Token types: HR Client Access Token (system-to-system\n    for Full-Access HR APIs, valid 1 hour / 3,600 seconds); Client Access Token (Payroll\
  \ and Restricted-Access APIs, valid\n    15 minutes / 900 seconds); HR User Access Token (user-level, \"deprecated — avoid use in new integrations\").'\n  sources:\n  - https://api-docs.sprout.ph/\ndocs: https://developers.sprout.ph/developers/authorization\nnotes:\n- 'Every request carries both Ocp-Apim-Subscription-Key (Azure API Management subscription key) and Authorization: Bearer\n  {token}.'\n- Only one API Key is provisioned per client for universal API call tracking; Full-Access and Restricted-Access require different\n  credentials.\n- Partners receive clientId and clientSecret from Sprout and use the client_credentials grant against the partner gateway\n  https://developers-api-sb.sprout.ph/e/.\n- One-way SSO (Sprout to partner app) uses a Sprout-issued JWT verified with a per-client public key.\n"
source_yaml_url: https://artifacts.apis.io/sproutsolutions/authentication/sproutsolutions-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Human Resources
- Payroll
- Embedded Finance
- Philippines
- Workforce Management
---
