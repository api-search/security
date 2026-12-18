---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: hopin-to-openapi.yml
  format: yaml
  label: RingCentral Events API (formerly Hopin)
  slug: ringcentral-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hopin-to/openapi/hopin-to-openapi.yml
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
provider_slug: hopin-to
scheme_count: 2
schemes:
- description: Bearer Authentication
  docs_description: 'Requests carry the header Authorization: Bearer [YOUR-ACCESS-TOKEN] (docs Step 4).'
  in: header
  name: Bearer
  parameter: Authorization
  sources:
  - openapi/hopin-to-openapi.yml
  type: apiKey
- description: "This API uses OAuth 2 with the auth code grant flow. In order to get OAuth details,\n            organisers need to contact support: https://support.ringcentral.com/events.html/."
  docs_description: '"All calls to the RingCentral Events API need to be authenticated using OAuth 2 with the Resource Indicators extension." The authorize and token requests carry a resource parameter (a RingCentral Events user or organization, communicated via the app-store intention_url preflight). Access tokens are time limited and refreshed with grant_type=refresh_token. "In order to get an OAuth application created, please contact our Support team."'
  extensions:
  - RFC 8707 Resource Indicators (resource parameter)
  flows:
  - authorizationUrl: https://events.ringcentral.com/oauth/authorize
    flow: authorizationCode
    refresh: true
    scopes: 0
    tokenUrl: https://events.ringcentral.com/oauth/token
  name: OAuth
  sample: https://github.com/hopin-team/rce-external-api-oauth-sample
  sources:
  - openapi/hopin-to-openapi.yml
  type: oauth2
slug: hopin-to-authentication
source_filename: hopin-to-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://developer.events.ringcentral.com/external-api/guides/authentication\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: Bearer\n  type: apiKey\n  in: header\n  parameter: Authorization\n  description: Bearer Authentication\n  sources:\n  - openapi/hopin-to-openapi.yml\n  docs_description: 'Requests carry the header Authorization: Bearer [YOUR-ACCESS-TOKEN] (docs Step 4).'\n- name: OAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://events.ringcentral.com/oauth/authorize\n    tokenUrl: https://events.ringcentral.com/oauth/token\n    scopes: 0\n    refresh: true\n  description: \"This API uses OAuth 2 with the auth code grant flow. In order to get OAuth details,\\n            organisers need to contact support: https://support.ringcentral.com/events.html/.\"\n  sources:\n  - openapi/hopin-to-openapi.yml\n\
  \  docs_description: '\"All calls to the RingCentral Events API need to be authenticated using OAuth 2 with the Resource Indicators extension.\" The authorize and token requests carry a resource parameter\n    (a RingCentral Events user or organization, communicated via the app-store intention_url preflight). Access tokens are time limited and refreshed with grant_type=refresh_token. \"In order to get an OAuth\n    application created, please contact our Support team.\"'\n  extensions:\n  - RFC 8707 Resource Indicators (resource parameter)\n  sample: https://github.com/hopin-team/rce-external-api-oauth-sample\ndocs: https://developer.events.ringcentral.com/external-api/guides/authentication\ntoken_lifetime: time limited; token response carries \"expires\" in seconds\n"
source_yaml_url: https://artifacts.apis.io/hopin-to/authentication/hopin-to-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- Virtual Events
- Hybrid Events
- Event Management
- Live Streaming
- Video
- Acquired
---
