---
anonymous_access: false
api_key_in: []
api_specs:
- filename: richardkemp-uk-openapi-generated.yml
  format: yaml
  label: Richard Kemp API
  slug: richardkemp-uk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/richardkemp-uk/openapi/_ae-authored/richardkemp-uk-openapi-generated.yml
auth_types: []
description: Cal.com API uses OAuth 2.0 bearer tokens and also accepts API keys in the Authorization header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Richard Kemp Authentication
name_suffix: Authentication
oauth_flows: []
overview: Richard Kemp declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Richard Kemp
provider_slug: richardkemp-uk
scheme_count: 2
schemes:
- evidence: If accessed using an OAuth access token, the APPS_WRITE scope is required.
  header: Authorization
  how_to_obtain: Create an OAuth client via https://app.cal.com/settings/developer/oauth, select scopes, and complete the OAuth flow to receive a bearer token.
  location: header
  name: Authorization
  scopes:
  - APPS_WRITE
  type: http-bearer
- evidence: Authorize apps with Cal.com accounts using OAuth
  flows:
  - client_credentials
  - authorization_code
  how_to_obtain: Create an OAuth client via https://app.cal.com/settings/developer/oauth, select at least one scope, and follow the OAuth client credentials or authorization code flow.
  name: Cal.com OAuth
  scopes:
  - EVENT_TYPE_READ
  - EVENT_TYPE_WRITE
  - BOOKING_READ
  - BOOKING_WRITE
  - SCHEDULE_READ
  - SCHEDULE_WRITE
  - APPS_READ
  - APPS_WRITE
  - PROFILE_READ
  - PROFILE_WRITE
  - WEBHOOK_READ
  - WEBHOOK_WRITE
  - VERIFIED_RESOURCES_READ
  - VERIFIED_RESOURCES_WRITE
  - CREDITS_READ
  - CREDITS_WRITE
  - INSIGHTS_READ
  type: oauth2
slug: richardkemp-uk-authentication
source_filename: richardkemp-uk-authentication.yml
source_heading: Authentication Profile
source_url: https://cal.com/docs/api-reference/v2/oauth
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://cal.com/docs/api-reference/v2/oauth\nsources:\n- https://cal.com/docs/api-reference/v2/oauth\n- https://cal.com/docs/api-reference/v2/calendars/get-oauth-connect-url\n- https://cal.com/docs/api-reference/v2/conferencing/get-oauth-conferencing-app-auth-url\n- https://cal.com/docs/features/delegation-credentials.md\ndescription: Cal.com API uses OAuth 2.0 bearer tokens and also accepts API keys in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: If accessed using an OAuth access token, the APPS_WRITE scope is required.\n  location: header\n  header: Authorization\n  scopes:\n  - APPS_WRITE\n  how_to_obtain: Create an OAuth client via https://app.cal.com/settings/developer/oauth, select scopes, and complete the OAuth flow to receive\n    a bearer token.\n- type: oauth2\n  name: Cal.com OAuth\n  evidence: Authorize apps with Cal.com\
  \ accounts using OAuth\n  flows:\n  - client_credentials\n  - authorization_code\n  scopes:\n  - EVENT_TYPE_READ\n  - EVENT_TYPE_WRITE\n  - BOOKING_READ\n  - BOOKING_WRITE\n  - SCHEDULE_READ\n  - SCHEDULE_WRITE\n  - APPS_READ\n  - APPS_WRITE\n  - PROFILE_READ\n  - PROFILE_WRITE\n  - WEBHOOK_READ\n  - WEBHOOK_WRITE\n  - VERIFIED_RESOURCES_READ\n  - VERIFIED_RESOURCES_WRITE\n  - CREDITS_READ\n  - CREDITS_WRITE\n  - INSIGHTS_READ\n  how_to_obtain: Create an OAuth client via https://app.cal.com/settings/developer/oauth, select at least one scope, and follow the OAuth client\n    credentials or authorization code flow.\ndocs: https://cal.com/docs/api-reference/v2/oauth\n"
source_yaml_url: https://artifacts.apis.io/richardkemp-uk/authentication/richardkemp-uk-authentication.yml
summary_line: 2 schemes
tags:
- Artificial Intelligence
- Automation
- Small Business
- Workflows
- Implementation
---
