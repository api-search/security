---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: autarc-account-api-openapi.yml
  format: yaml
  label: autarc Account API
  slug: autarc-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-account-api-openapi.yml
- filename: autarc-customer-portal-api-openapi.yml
  format: yaml
  label: autarc Customer Portal API
  slug: autarc-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-customer-portal-api-openapi.yml
- filename: autarc-customers-api-openapi.yml
  format: yaml
  label: autarc Customers API
  slug: autarc-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-customers-api-openapi.yml
- filename: autarc-enquiries-api-openapi.yml
  format: yaml
  label: autarc Enquiries API
  slug: autarc-enquiries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-enquiries-api-openapi.yml
- filename: autarc-files-api-openapi.yml
  format: yaml
  label: autarc Files API
  slug: autarc-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-files-api-openapi.yml
- filename: autarc-jobs-api-openapi.yml
  format: yaml
  label: autarc Jobs API
  slug: autarc-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-jobs-api-openapi.yml
- filename: autarc-offer-api-openapi.yml
  format: yaml
  label: autarc Offer API
  slug: autarc-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-offer-api-openapi.yml
- filename: autarc-products-api-openapi.yml
  format: yaml
  label: autarc Products API
  slug: autarc-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-products-api-openapi.yml
- filename: autarc-project-stages-api-openapi.yml
  format: yaml
  label: autarc Project Stages API
  slug: autarc-project-stages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-project-stages-api-openapi.yml
- filename: autarc-projects-api-openapi.yml
  format: yaml
  label: autarc Projects API
  slug: autarc-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-projects-api-openapi.yml
- filename: autarc-pv-plannings-api-openapi.yml
  format: yaml
  label: autarc PV plannings API
  slug: autarc-pv-plannings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-pv-plannings-api-openapi.yml
- filename: autarc-radiators-api-openapi.yml
  format: yaml
  label: autarc Radiators API
  slug: autarc-radiators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-radiators-api-openapi.yml
- filename: autarc-rooms-api-openapi.yml
  format: yaml
  label: autarc Rooms API
  slug: autarc-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-rooms-api-openapi.yml
- filename: autarc-subsidy-applications-api-openapi.yml
  format: yaml
  label: autarc Subsidy Applications API
  slug: autarc-subsidy-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-subsidy-applications-api-openapi.yml
- filename: autarc-tasks-api-openapi.yml
  format: yaml
  label: autarc Tasks API
  slug: autarc-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-tasks-api-openapi.yml
- filename: autarc-team-members-api-openapi.yml
  format: yaml
  label: autarc Team Members API
  slug: autarc-team-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-team-members-api-openapi.yml
- filename: autarc-teams-api-openapi.yml
  format: yaml
  label: autarc Teams API
  slug: autarc-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-teams-api-openapi.yml
- filename: autarc-time-entries-api-openapi.yml
  format: yaml
  label: autarc Time entries API
  slug: autarc-time-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/autarc/openapi/autarc-time-entries-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: autarc Authentication
name_suffix: Authentication
oauth_flows: []
overview: autarc secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: autarc
provider_slug: autarc
scheme_count: 2
schemes:
- description: Include this key in the X-Api-Key header with all requests. Keys are issued to registered users and should be kept confidential. Create and revoke keys in Settings > Integrations > API.
  in: header
  name: apiKeyAuth
  parameter: X-Api-Key
  sources:
  - openapi/autarc-openapi.yml
  type: apiKey
- authorizationUrl: https://auth.autarc.energy/oauth2/auth
  flow: authorizationCode
  header: 'Authorization: Bearer ACCESS_TOKEN'
  name: oauth2-authorization-code
  note: 'Documented in the guides section of the provider OpenAPI info.description, not declared as a securityScheme. The docs say: "You likely don''t need this guide. Please reach out if you think you need OAuth 2.0." The link text names auth.autarc.energy while the link target is auth.staging.autarc.energy.'
  registration: Currently we don't support self registration of applications. Please contact us to register your application and get the client ID and client secret.
  scopes:
  - offline_access
  sources:
  - https://docs.autarc.energy/openapi.yaml
  tokenUrl: https://auth.autarc.energy/oauth2/token
  type: oauth2
slug: autarc-authentication
source_filename: autarc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource:\n- https://docs.autarc.energy/openapi.yaml\n- openapi/autarc-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Include this key in the X-Api-Key header with all requests. Keys are issued to registered users and should be kept confidential. Create and revoke keys in Settings > Integrations > API.\n  sources:\n  - openapi/autarc-openapi.yml\n- name: oauth2-authorization-code\n  type: oauth2\n  flow: authorizationCode\n  authorizationUrl: https://auth.autarc.energy/oauth2/auth\n  tokenUrl: https://auth.autarc.energy/oauth2/token\n  scopes:\n  - offline_access\n  header: 'Authorization: Bearer ACCESS_TOKEN'\n  registration: Currently we don't support self registration of applications. Please contact us to register your application and get the client ID and client secret.\n  note: 'Documented in the\
  \ guides section of the provider OpenAPI info.description, not declared as a securityScheme. The docs say: \"You likely don''t need this guide. Please reach out if you think you\n    need OAuth 2.0.\" The link text names auth.autarc.energy while the link target is auth.staging.autarc.energy.'\n  sources:\n  - https://docs.autarc.energy/openapi.yaml\ndocs: https://docs.autarc.energy/\nrestricted_keys:\n  description: When you create an API key, you can limit it to read or write access per resource (projects, customers, offers, …). Write access includes read access. GET requests need read access; POST,\n    PATCH and DELETE requests need write access. GET /v1/account works with every key.\n  refusal:\n    status: 403\n    errorCode: api_key_scope\n  legacy_host_note: Restricted API keys only work on the Go API (https://api3.autarc.energy/v1). The legacy NestJS host refuses them with 403 Forbidden.\nkey_management: Create and revoke keys in Settings > Integrations > API. API keys are scoped\
  \ to the company that created them.\n"
source_yaml_url: https://artifacts.apis.io/autarc/authentication/autarc-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Energy
- Heat Pumps
- Solar
- Construction
- CRM
- Field Service Management
- Webhook
---
