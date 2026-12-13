---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: google-adsense-adsense-accounts-api-openapi.yml
  format: yaml
  label: Google AdSense Management Adsense Adsense Accounts API
  slug: google-adsense-adsense-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-adsense/openapi/google-adsense-adsense-accounts-api-openapi.yml
- filename: google-adsense-adsenseplatform-platforms-api-openapi.yml
  format: yaml
  label: Google AdSense Management Adsense Adsenseplatform Platforms API
  slug: google-adsense-adsenseplatform-platforms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/google-adsense/openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Google AdSense Management Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Google AdSense Management secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Google AdSense Management
provider_slug: google-adsense
scheme_count: 2
schemes:
- flows:
  - authorizationUrl: https://accounts.google.com/o/oauth2/auth
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://oauth2.googleapis.com/token
  name: oauth2
  sources:
  - openapi/_superseded/google-adsense-accounts-api-openapi.yml
  - openapi/_superseded/google-adsense-ad-units-api-openapi.yml
  - openapi/_superseded/google-adsense-adclients-api-openapi.yml
  - openapi/google-adsense-adsense-accounts-api-openapi.yml
  - openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml
  - openapi/_superseded/google-adsense-payments-api-openapi.yml
  - openapi/_superseded/google-adsense-reports-generate-api-openapi.yml
  type: oauth2
- description: API key; accepted by methods that do not need user data.
  in: query
  name: apiKey
  parameter: key
  sources:
  - openapi/google-adsense-adsense-accounts-api-openapi.yml
  - openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml
  type: apiKey
slug: google-adsense-authentication
source_filename: google-adsense-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: derived\nsource: openapi/_superseded/google-adsense-accounts-api-openapi.yml, openapi/_superseded/google-adsense-ad-units-api-openapi.yml,\n  openapi/_superseded/google-adsense-adclients-api-openapi.yml, openapi/google-adsense-adsense-accounts-api-openapi.yml,\n  openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml, openapi/_superseded/google-adsense-payments-api-openapi.yml,\n  openapi/_superseded/google-adsense-reports-generate-api-openapi.yml\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - query\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://accounts.google.com/o/oauth2/auth\n    tokenUrl: https://oauth2.googleapis.com/token\n    scopes: 2\n  sources:\n  - openapi/_superseded/google-adsense-accounts-api-openapi.yml\n  - openapi/_superseded/google-adsense-ad-units-api-openapi.yml\n  - openapi/_superseded/google-adsense-adclients-api-openapi.yml\n\
  \  - openapi/google-adsense-adsense-accounts-api-openapi.yml\n  - openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml\n  - openapi/_superseded/google-adsense-payments-api-openapi.yml\n  - openapi/_superseded/google-adsense-reports-generate-api-openapi.yml\n- name: apiKey\n  type: apiKey\n  in: query\n  parameter: key\n  description: API key; accepted by methods that do not need user data.\n  sources:\n  - openapi/google-adsense-adsense-accounts-api-openapi.yml\n  - openapi/google-adsense-adsenseplatform-platforms-api-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/google-adsense/authentication/google-adsense-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Ad Units
- AD Sense
- Advertising
- Monetization
- Publishers
- Reports
- Revenue
---
