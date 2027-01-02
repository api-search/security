---
anonymous_access: false
api_key_in: []
api_specs:
- filename: findtime-io-time-intelligence-api-openapi-generated.yml
  format: yaml
  label: findtime.io Time Intelligence API
  slug: time-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findtime-io/openapi/_ae-authored/findtime-io-time-intelligence-api-openapi-generated.yml
- filename: findtime-io-booking-api-openapi-generated.yml
  format: yaml
  label: findtime.io Booking API
  slug: booking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findtime-io/openapi/_ae-authored/findtime-io-booking-api-openapi-generated.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: findtime.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: findtime.io secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: findtime.io
provider_slug: findtime-io
scheme_count: 3
schemes:
- applies_to:
  - https://time-api.findtime.io
  - https://mcp.findtime.io/mcp
  description: 'Every Time API request uses Authorization: Bearer YOUR_SECRET_KEY. Developer keys are created from a Google-authenticated findtime.io account, shown once at creation, revocable; keys start with ftk_live_ and also work in the local MCP package (FINDTIME_TIME_API_KEY) and as a bearer token on the hosted MCP endpoint, where they are granted time:read and meetings:plan.'
  docs: https://findtime.io/developers/keys/
  key_prefix: ftk_live_
  name: bearerApiKey
  scheme: bearer
  type: http
- applies_to:
  - https://mcp.findtime.io/mcp
  description: 'Hosted MCP primary auth: OAuth 2.1 authorization code with PKCE S256, sign-in with Google; dynamic client registration supported. Access tokens expire after 1 hour, refresh tokens after 30 days.'
  docs: https://findtime.io/developers/mcp/#remote
  flows:
    authorizationCode:
      authorizationUrl: https://mcp.findtime.io/oauth/authorize
      refreshUrl: https://mcp.findtime.io/oauth/token
      registrationUrl: https://mcp.findtime.io/oauth/register
      scopes:
        booking:host: Host booking tools
        booking:request: request_booking and reschedule_booking
        meetings:plan: find_meeting_time and saved-team writes
        time:read: Time, timezone, DST, conversion, location and help tools
      tokenUrl: https://mcp.findtime.io/oauth/token
  name: mcpOAuth
  pkce: S256
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  - none
  type: oauth2
- applies_to:
  - https://api.findtime.io
  description: 'Booking API: reading a host profile and open times needs no sign-in; requests, reschedule and every host route need the signed-in findtime account behind the call (scopes booking:request / booking:host); status, history and cancel take the guest''s guestTrackingToken or guestHistoryToken. The hosted MCP passes that identity to the booking server, so the docs advise using the MCP tools for writes.'
  docs: https://findtime.io/developers/
  name: bookingAccount
  type: oauth2
slug: findtime-io-authentication
source_filename: findtime-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: findtime.io authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource: https://findtime.io/developers/keys/, https://findtime.io/developers/#quick-reference, https://findtime.io/developers/mcp/#remote, https://mcp.findtime.io/.well-known/oauth-authorization-server\ndocs: https://findtime.io/developers/keys/\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  applies_to:\n  - https://time-api.findtime.io\n  - https://mcp.findtime.io/mcp\n  description: 'Every Time API request uses Authorization: Bearer YOUR_SECRET_KEY. Developer keys are created from a Google-authenticated findtime.io\n    account, shown once at creation, revocable; keys start with ftk_live_ and also work in the local MCP package (FINDTIME_TIME_API_KEY) and as\n    a bearer token on the hosted MCP endpoint, where they are granted time:read and meetings:plan.'\n  key_prefix: ftk_live_\n  docs: https://findtime.io/developers/keys/\n- name:\
  \ mcpOAuth\n  type: oauth2\n  applies_to:\n  - https://mcp.findtime.io/mcp\n  description: 'Hosted MCP primary auth: OAuth 2.1 authorization code with PKCE S256, sign-in with Google; dynamic client registration supported.\n    Access tokens expire after 1 hour, refresh tokens after 30 days.'\n  flows:\n    authorizationCode:\n      authorizationUrl: https://mcp.findtime.io/oauth/authorize\n      tokenUrl: https://mcp.findtime.io/oauth/token\n      refreshUrl: https://mcp.findtime.io/oauth/token\n      registrationUrl: https://mcp.findtime.io/oauth/register\n      scopes:\n        time:read: Time, timezone, DST, conversion, location and help tools\n        meetings:plan: find_meeting_time and saved-team writes\n        booking:request: request_booking and reschedule_booking\n        booking:host: Host booking tools\n  pkce: S256\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  - none\n  docs: https://findtime.io/developers/mcp/#remote\n- name: bookingAccount\n\
  \  type: oauth2\n  applies_to:\n  - https://api.findtime.io\n  description: 'Booking API: reading a host profile and open times needs no sign-in; requests, reschedule and every host route need the signed-in\n    findtime account behind the call (scopes booking:request / booking:host); status, history and cancel take the guest''s guestTrackingToken\n    or guestHistoryToken. The hosted MCP passes that identity to the booking server, so the docs advise using the MCP tools for writes.'\n  docs: https://findtime.io/developers/\n"
source_yaml_url: https://artifacts.apis.io/findtime-io/authentication/findtime-io-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Timezone
- Scheduling
- Meeting Planning
- Calendar
- MCP
- Booking
- Date & Time
---
