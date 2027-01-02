---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rustore-openapi-generated.yml
  format: yaml
  label: RuStore Push API
  slug: rustore-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rustore/openapi/_ae-authored/rustore-openapi-generated.yml
- filename: rustore-openapi-generated.yml
  format: yaml
  label: RuStore Public API
  slug: rustore-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rustore/openapi/_ae-authored/rustore-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RuStore Authentication
name_suffix: Authentication
oauth_flows: []
overview: RuStore declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RuStore
provider_slug: rustore
scheme_count: 2
schemes:
- api: RuStore Public API
  description: JWE access token passed in the Public-Token header. Obtained from POST https://public-api-m.rustore.ru/public/auth with companyId (or keyId), timestamp and a signature computed with an RSA private key generated in RuStore Console (Company/Developer > API RuStore > Create a key). The JWE token validity period is 900 seconds, after which it must be obtained again.
  header: Public-Token
  in: header
  key_management:
    algorithm: RSA
    generated_in: RuStore Console
    rotation: Replace key in Console; the old key stops working.
    scoping: Each private key is restricted to selected applications and selected RuStore API methods; scope can be edited without changing the key value.
    who_can_generate: Company Owner and Administrator roles
  name: PublicToken
  token_lifetime_seconds: 900
  type: apiKey
- api: RuStore Push API and Push Topics API
  description: 'Project service token (S2S token) generated in RuStore Console under Push Notifications > Projects, sent as Authorization: Bearer {service-token}. Up to five service tokens per project.'
  header: Authorization
  name: ServiceToken
  scheme: bearer
  type: http
slug: rustore-authentication
source_filename: rustore-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.rustore.ru/help/en/work-with-rustore-api/api-authorization-process\n- https://www.rustore.ru/help/en/work-with-rustore-api/api-authorization-token\n- https://www.rustore.ru/help/en/work-with-rustore-api/api-upload-publication-app/get-app-list\n- https://www.rustore.ru/help/en/sdk/push-notifications/send-push-notifications\n- https://www.rustore.ru/help/en/sdk/push-notifications/test-push-notifications\ndocs: https://www.rustore.ru/help/en/work-with-rustore-api/api-authorization-process\nschemes:\n- name: PublicToken\n  api: RuStore Public API\n  type: apiKey\n  in: header\n  header: Public-Token\n  description: JWE access token passed in the Public-Token header. Obtained from POST https://public-api-m.rustore.ru/public/auth with companyId\n    (or keyId), timestamp and a signature computed with an RSA private key generated in RuStore Console (Company/Developer > API RuStore > Create\n    a key). The JWE token\
  \ validity period is 900 seconds, after which it must be obtained again.\n  token_lifetime_seconds: 900\n  key_management:\n    generated_in: RuStore Console\n    algorithm: RSA\n    who_can_generate: Company Owner and Administrator roles\n    scoping: Each private key is restricted to selected applications and selected RuStore API methods; scope can be edited without changing the\n      key value.\n    rotation: Replace key in Console; the old key stops working.\n- name: ServiceToken\n  api: RuStore Push API and Push Topics API\n  type: http\n  scheme: bearer\n  header: Authorization\n  description: 'Project service token (S2S token) generated in RuStore Console under Push Notifications > Projects, sent as Authorization: Bearer\n    {service-token}. Up to five service tokens per project.'\nnon_interactive: true\nnote: Both schemes are machine-to-machine; no OAuth flow is documented for these APIs.\n"
source_yaml_url: https://artifacts.apis.io/rustore/authentication/rustore-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Push Notifications
- Mobile
- Android
- App Store
- Messaging
- In-App Payments
---
