---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hopin-com-openapi.yml
  format: yaml
  label: RingCentral Events External API (formerly Hopin)
  slug: ringcentral-events-external-api-formerly-hopin
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin-com/openapi/hopin-com-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Hopin Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Hopin secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Hopin
provider_slug: hopin-com
scheme_count: 2
schemes:
- description: Bearer Authentication
  in: header
  name: Bearer
  parameter: Authorization
  sources:
  - openapi/hopin-com-openapi.yml
  type: apiKey
- description: "This API uses OAuth 2 with the auth code grant flow. In order to get OAuth details,\n            organisers need to contact support: https://support.ringcentral.com/events.html/."
  flows:
  - authorizationUrl: /oauth/authorize
    flow: authorizationCode
    scopes: 0
    tokenUrl: /oauth/token
  name: OAuth
  sources:
  - openapi/hopin-com-openapi.yml
  type: oauth2
slug: hopin-com-authentication
source_filename: hopin-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://developer.events.ringcentral.com/external-api/guides/authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Bearer Authentication\n  sources:\n  - openapi/hopin-com-openapi.yml\n- name: OAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: /oauth/authorize\n    tokenUrl: /oauth/token\n    scopes: 0\n  description: \"This API uses OAuth 2 with the auth code grant flow. In order to get OAuth details,\\n            organisers need to contact support: https://support.ringcentral.com/events.html/.\"\n  sources:\n  - openapi/hopin-com-openapi.yml\ndocs: https://developer.events.ringcentral.com/external-api/guides/authentication\ndocumented_flow:\n  grant: authorization_code with refresh_token\n  extension: 'OAuth 2 Resource\
  \ Indicators (RFC 8707): a resource parameter (https://events.ringcentral.com/organizations/<organization_id>) is passed to authorize and token requests'\n  authorization_url: https://events.ringcentral.com/oauth/authorize\n  token_url: https://events.ringcentral.com/oauth/token\n  client_auth: client_id and client_secret in the token request body\n  token_type: 'bearer, sent as Authorization: Bearer <token>'\n  token_lifetime: time limited; expires returned in seconds; refresh tokens rotate on refresh\n  client_registration: OAuth applications are created by contacting RingCentral Events support (redirect_uri and intention_uri required); apps are installed into Organizations via the App Store\n  sample: https://github.com/hopin-team/rce-external-api-oauth-sample\nnon_interactive: false\nnote: The spec also declares a Bearer apiKey-style scheme on the Authorization header; the docs say all calls must be authenticated with OAuth 2, so that scheme carries the OAuth access token.\n"
source_yaml_url: https://artifacts.apis.io/hopin-com/authentication/hopin-com-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Events
- Virtual Events
- Hybrid Events
- Webinars
- Event Management
- RingCentral
---
