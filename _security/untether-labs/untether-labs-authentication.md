---
anonymous_access: false
api_key_in: []
api_specs:
- filename: untether-labs-appointment-types-api-openapi.yml
  format: yaml
  label: Untether Labs Appointment Types API
  slug: untether-labs-appointment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-appointment-types-api-openapi.yml
- filename: untether-labs-appointments-api-openapi.yml
  format: yaml
  label: Untether Labs Appointments API
  slug: untether-labs-appointments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-appointments-api-openapi.yml
- filename: untether-labs-employment-types-api-openapi.yml
  format: yaml
  label: Untether Labs Employment Types API
  slug: untether-labs-employment-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-employment-types-api-openapi.yml
- filename: untether-labs-forecasting-api-openapi.yml
  format: yaml
  label: Untether Labs Forecasting API
  slug: untether-labs-forecasting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-forecasting-api-openapi.yml
- filename: untether-labs-providers-api-openapi.yml
  format: yaml
  label: Untether Labs Providers API
  slug: untether-labs-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-providers-api-openapi.yml
- filename: untether-labs-reporting-api-openapi.yml
  format: yaml
  label: Untether Labs Reporting API
  slug: untether-labs-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-reporting-api-openapi.yml
- filename: untether-labs-roles-api-openapi.yml
  format: yaml
  label: Untether Labs Roles API
  slug: untether-labs-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-roles-api-openapi.yml
- filename: untether-labs-settings-api-openapi.yml
  format: yaml
  label: Untether Labs Settings API
  slug: untether-labs-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-settings-api-openapi.yml
- filename: untether-labs-shifts-api-openapi.yml
  format: yaml
  label: Untether Labs Shifts API
  slug: untether-labs-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-shifts-api-openapi.yml
- filename: untether-labs-teams-api-openapi.yml
  format: yaml
  label: Untether Labs Teams API
  slug: untether-labs-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-teams-api-openapi.yml
- filename: untether-labs-time-off-api-openapi.yml
  format: yaml
  label: Untether Labs Time Off API
  slug: untether-labs-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-time-off-api-openapi.yml
- filename: untether-labs-timekeeping-api-openapi.yml
  format: yaml
  label: Untether Labs Timekeeping API
  slug: untether-labs-timekeeping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-timekeeping-api-openapi.yml
- filename: untether-labs-users-api-openapi.yml
  format: yaml
  label: Untether Labs Users API
  slug: untether-labs-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/untether-labs/openapi/untether-labs-users-api-openapi.yml
auth_types:
- oauth2
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Untether Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Untether Labs secures its APIs with oauth2 and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Untether Labs
provider_slug: untether-labs
scheme_count: 3
schemes:
- header: 'Authorization: Bearer {ACCESS_TOKEN}'
  name: BearerAuth
  scheme: bearer
  sources:
  - openapi/untether-labs-openapi.yml
  type: http
- credential_provisioning: API access must be enabled for your company; an admin creates API clients in Company settings > API clients. The secret is shown only once and can be rotated; rotation invalidates the old secret immediately.
  flow: client_credentials
  name: OAuth2ClientCredentials
  scopes: none documented
  sources:
  - https://developers.untetherlabs.com/accessing-the-api
  token_lifetime_seconds: 3600
  token_response_fields:
  - access_token
  - token_type
  - expires_in
  - expires_at
  token_url: https://auth.untetherlabs.com/oauth2/token
  type: oauth2
- flow: client_credentials
  name: LegacyOAuth2ClientCredentials
  note: Clients created by Untether support before self-service API clients; no end-of-life date yet, to be announced in advance.
  sources:
  - https://developers.untetherlabs.com/accessing-the-api
  status: legacy
  token_url: https://app.untetherlabs.com/api/oauth/token
  type: oauth2
slug: untether-labs-authentication
source_filename: untether-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://developers.untetherlabs.com/accessing-the-api\ndocs: https://developers.untetherlabs.com/accessing-the-api\nsummary:\n  types:\n  - oauth2\n  - http\n  note: OAuth 2.0 client_credentials grant exchanged for a short-lived Bearer token; the OpenAPI declares only an http bearer scheme.\nschemes:\n- name: BearerAuth\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/untether-labs-openapi.yml\n  header: 'Authorization: Bearer {ACCESS_TOKEN}'\n- name: OAuth2ClientCredentials\n  type: oauth2\n  flow: client_credentials\n  token_url: https://auth.untetherlabs.com/oauth2/token\n  token_lifetime_seconds: 3600\n  token_response_fields:\n  - access_token\n  - token_type\n  - expires_in\n  - expires_at\n  credential_provisioning: API access must be enabled for your company; an admin creates API clients in Company settings > API clients. The secret is shown only once and can be rotated; rotation invalidates the old secret immediately.\n\
  \  scopes: none documented\n  sources:\n  - https://developers.untetherlabs.com/accessing-the-api\n- name: LegacyOAuth2ClientCredentials\n  type: oauth2\n  flow: client_credentials\n  token_url: https://app.untetherlabs.com/api/oauth/token\n  status: legacy\n  note: Clients created by Untether support before self-service API clients; no end-of-life date yet, to be announced in advance.\n  sources:\n  - https://developers.untetherlabs.com/accessing-the-api\n"
source_yaml_url: https://artifacts.apis.io/untether-labs/authentication/untether-labs-authentication.yml
summary_line: oauth2/http · 3 schemes
tags:
- AI Scheduling
- Workforce Management
- Healthcare
- AI Agents
- Forecasting
- Mobile App
- Integration
---
