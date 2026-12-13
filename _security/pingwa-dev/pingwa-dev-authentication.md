---
anonymous_access: false
api_key_in: []
api_specs:
- filename: pingwa-dev-account-api-openapi.yml
  format: yaml
  label: Pingwa Account API
  slug: pingwa-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-account-api-openapi.yml
- filename: pingwa-dev-actions-api-openapi.yml
  format: yaml
  label: Pingwa Actions API
  slug: pingwa-dev-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-actions-api-openapi.yml
- filename: pingwa-dev-ask-api-openapi.yml
  format: yaml
  label: Pingwa Ask API
  slug: pingwa-dev-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-ask-api-openapi.yml
- filename: pingwa-dev-auth-api-openapi.yml
  format: yaml
  label: Pingwa Auth API
  slug: pingwa-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-auth-api-openapi.yml
- filename: pingwa-dev-billing-api-openapi.yml
  format: yaml
  label: Pingwa Billing API
  slug: pingwa-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-billing-api-openapi.yml
- filename: pingwa-dev-c-api-openapi.yml
  format: yaml
  label: Pingwa C API
  slug: pingwa-dev-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-c-api-openapi.yml
- filename: pingwa-dev-checks-api-openapi.yml
  format: yaml
  label: Pingwa Checks API
  slug: pingwa-dev-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-checks-api-openapi.yml
- filename: pingwa-dev-guests-api-openapi.yml
  format: yaml
  label: Pingwa Guests API
  slug: pingwa-dev-guests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-guests-api-openapi.yml
- filename: pingwa-dev-health-api-openapi.yml
  format: yaml
  label: Pingwa Health API
  slug: pingwa-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-health-api-openapi.yml
- filename: pingwa-dev-hooks-api-openapi.yml
  format: yaml
  label: Pingwa Hooks API
  slug: pingwa-dev-hooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-hooks-api-openapi.yml
- filename: pingwa-dev-inbox-api-openapi.yml
  format: yaml
  label: Pingwa Inbox API
  slug: pingwa-dev-inbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-inbox-api-openapi.yml
- filename: pingwa-dev-keys-api-openapi.yml
  format: yaml
  label: Pingwa Keys API
  slug: pingwa-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-keys-api-openapi.yml
- filename: pingwa-dev-me-api-openapi.yml
  format: yaml
  label: Pingwa Me API
  slug: pingwa-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-me-api-openapi.yml
- filename: pingwa-dev-media-api-openapi.yml
  format: yaml
  label: Pingwa Media API
  slug: pingwa-dev-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-media-api-openapi.yml
- filename: pingwa-dev-messages-api-openapi.yml
  format: yaml
  label: Pingwa Messages API
  slug: pingwa-dev-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-messages-api-openapi.yml
- filename: pingwa-dev-notify-api-openapi.yml
  format: yaml
  label: Pingwa Notify API
  slug: pingwa-dev-notify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-notify-api-openapi.yml
- filename: pingwa-dev-oauth-api-openapi.yml
  format: yaml
  label: Pingwa OAuth API
  slug: pingwa-dev-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-oauth-api-openapi.yml
- filename: pingwa-dev-registrations-api-openapi.yml
  format: yaml
  label: Pingwa Registrations API
  slug: pingwa-dev-registrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-registrations-api-openapi.yml
- filename: pingwa-dev-schedules-api-openapi.yml
  format: yaml
  label: Pingwa Schedules API
  slug: pingwa-dev-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-schedules-api-openapi.yml
- filename: pingwa-dev-team-api-openapi.yml
  format: yaml
  label: Pingwa Team API
  slug: pingwa-dev-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-team-api-openapi.yml
- filename: pingwa-dev-webhooks-api-openapi.yml
  format: yaml
  label: Pingwa Webhooks API
  slug: pingwa-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingwa-dev/openapi/pingwa-dev-webhooks-api-openapi.yml
auth_types: []
description: OAuth2 authentication using the standard authorization code flow.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pingwa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pingwa declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pingwa
provider_slug: pingwa-dev
scheme_count: 1
schemes:
- authorize_url: /oauth/authorize
  evidence: GET /oauth/authorize
  flows:
  - authorization_code
  how_to_obtain: Obtain an authorization code via the /oauth/authorize endpoint, then exchange it for an access token at /oauth/token.
  name: OAuth2
  type: oauth2
slug: pingwa-dev-authentication
source_filename: pingwa-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://pingwa.dev/docs#/default/providers_v1_auth_oauth_providers_get
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://pingwa.dev/docs#/default/providers_v1_auth_oauth_providers_get\nsources:\n- https://pingwa.dev/docs#/default/providers_v1_auth_oauth_providers_get\n- https://pingwa.dev/docs#/default/link_intent_v1_auth_oauth_link_intent_post\n- https://pingwa.dev/docs#/default/start_v1_auth_oauth__provider__start_get\n- https://pingwa.dev/docs#/default/callback_v1_auth_oauth__provider__callback_get\ndescription: OAuth2 authentication using the standard authorization code flow.\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: GET /oauth/authorize\n  flows:\n  - authorization_code\n  authorize_url: /oauth/authorize\n  how_to_obtain: Obtain an authorization code via the /oauth/authorize endpoint, then exchange it for an access token at /oauth/token.\ndocs: https://pingwa.dev/docs#/default/providers_v1_auth_oauth_providers_get\n"
source_yaml_url: https://artifacts.apis.io/pingwa-dev/authentication/pingwa-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- WhatsApp
- Alerts
- Integration
- OpenAPI
---
