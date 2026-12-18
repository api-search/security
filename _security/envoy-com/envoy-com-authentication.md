---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: envoy-com-blocklists-api-openapi.yml
  format: yaml
  label: Envoy Blocklists API
  slug: envoy-com-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-blocklists-api-openapi.yml
- filename: envoy-com-companies-api-openapi.yml
  format: yaml
  label: Envoy Companies API
  slug: envoy-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-companies-api-openapi.yml
- filename: envoy-com-deliveries-api-openapi.yml
  format: yaml
  label: Envoy Deliveries API
  slug: envoy-com-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-deliveries-api-openapi.yml
- filename: envoy-com-desks-api-openapi.yml
  format: yaml
  label: Envoy Desks API
  slug: envoy-com-desks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-desks-api-openapi.yml
- filename: envoy-com-devices-api-openapi.yml
  format: yaml
  label: Envoy Devices API
  slug: envoy-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-devices-api-openapi.yml
- filename: envoy-com-employees-api-openapi.yml
  format: yaml
  label: Envoy Employees API
  slug: envoy-com-employees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-employees-api-openapi.yml
- filename: envoy-com-entries-api-openapi.yml
  format: yaml
  label: Envoy Entries API
  slug: envoy-com-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-entries-api-openapi.yml
- filename: envoy-com-flows-api-openapi.yml
  format: yaml
  label: Envoy Flows API
  slug: envoy-com-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-flows-api-openapi.yml
- filename: envoy-com-invites-api-openapi.yml
  format: yaml
  label: Envoy Invites API
  slug: envoy-com-invites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-invites-api-openapi.yml
- filename: envoy-com-locations-api-openapi.yml
  format: yaml
  label: Envoy Locations API
  slug: envoy-com-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-locations-api-openapi.yml
- filename: envoy-com-recurringinvites-api-openapi.yml
  format: yaml
  label: Envoy Recurring Invites API
  slug: envoy-com-recurringinvites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-recurringinvites-api-openapi.yml
- filename: envoy-com-reservations-api-openapi.yml
  format: yaml
  label: Envoy Reservations API
  slug: envoy-com-reservations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-reservations-api-openapi.yml
- filename: envoy-com-spaces-api-openapi.yml
  format: yaml
  label: Envoy Spaces API
  slug: envoy-com-spaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-spaces-api-openapi.yml
- filename: envoy-com-work-schedules-api-openapi.yml
  format: yaml
  label: Envoy Work Schedules API
  slug: envoy-com-work-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/envoy-com/openapi/envoy-com-work-schedules-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Envoy Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
- password
overview: Envoy secures its APIs with apiKey and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode and password flow(s).
provider_name: Envoy
provider_slug: envoy-com
scheme_count: 3
schemes:
- flows:
  - authorizationUrl: /authorize
    flow: authorizationCode
    scopes: 13
    tokenUrl: /token
  name: oauth2
  sources:
  - openapi/envoy-com-core-openapi.yml
  - openapi/envoy-com-spaces-openapi.yml
  - openapi/envoy-com-visitors-and-workplace-openapi.yml
  type: oauth2
- in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/envoy-com-core-openapi.yml
  - openapi/envoy-com-spaces-openapi.yml
  - openapi/envoy-com-visitors-and-workplace-openapi.yml
  type: apiKey
- flows:
  - authorizationUrl: https://app.envoy.com/a/auth/v0/authorize
    flow: authorizationCode
    scopes: 9
    tokenUrl: https://app.envoy.com/a/auth/v0/token
  - flow: password
    scopes: 9
    tokenUrl: https://app.envoy.com/a/auth/v0/token
  name: oauth
  sources:
  - openapi/envoy-com-legacy-visitor-openapi.yml
  type: oauth2
slug: envoy-com-authentication
source_filename: envoy-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: searched\nsource: https://developers.envoy.com/hub/reference/authentication-1\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\n  - password\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /authorize\n    tokenUrl: /token\n    scopes: 13\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/envoy-com-core-openapi.yml\n  - openapi/envoy-com-spaces-openapi.yml\n  - openapi/envoy-com-visitors-and-workplace-openapi.yml\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.envoy.com/a/auth/v0/authorize\n    tokenUrl: https://app.envoy.com/a/auth/v0/token\n    scopes: 9\n  - flow: password\n\
  \    tokenUrl: https://app.envoy.com/a/auth/v0/token\n    scopes: 9\n  sources:\n  - openapi/envoy-com-legacy-visitor-openapi.yml\ndocs: https://developers.envoy.com/hub/reference/authentication-1\nderived_from: openapi/ (derive-authentication.py baseline, kept below)\ndocumented:\n  summary: Envoy uses OAuth2 or long-lived API_KEY for authentication into the API. All API requests must be made over HTTPS.\n  app_types:\n    private: password flow grant or Client API Key\n    public: client credentials or authorization code flow\n  token_endpoints:\n  - https://api.envoy.com/oauth2/token\n  - https://app.envoy.com/a/auth/v0/token\n  authorization_endpoint: https://app.envoy.com/a/auth/v0/authorize\n  client_authentication: Basic auth header using the client ID and secret, base64 encoded\n  access_token_lifetime: 'Tokens expire after 24 hours (expires_in: 86400)'\n  refresh_token_lifetime_seconds: 2592000\n  refresh: grant_type=refresh_token; requires the token.refresh scope\n  api_key:\n\
  \    header: X-API-Key\n    note: Client API Key is long-lived and ONLY works with the newer https://api.envoy.com/v1/ APIs, not the legacy app.envoy.com endpoints\n    launched: '2022-08-10'\n  password_grant_constraint: The user account provided in the authorization request must be a global admin.\ndocs_pages:\n- https://developers.envoy.com/hub/reference/authentication-1\n- https://developers.envoy.com/hub/docs/authenticate-overview\n- https://developers.envoy.com/hub/docs/getting-an-access-and-refresh\n- https://developers.envoy.com/hub/docs/authentication-for-a-public-unlisted-app\n- https://developers.envoy.com/hub/docs/scopes\n"
source_yaml_url: https://artifacts.apis.io/envoy-com/authentication/envoy-com-authentication.yml
summary_line: apiKey/oauth2 · 3 schemes
tags:
- Company
- Visitor Management
- Workplace Management
- Facilities
- Security
- Webhooks
- Integrations
---
