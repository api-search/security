---
anonymous_access: false
api_key_in: []
api_specs:
- filename: bulksmsdirect-co-za-authentication-api-openapi.yml
  format: yaml
  label: Bulk SMS Direct Authentication API
  slug: bulksmsdirect-co-za-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksmsdirect-co-za/openapi/bulksmsdirect-co-za-authentication-api-openapi.yml
- filename: bulksmsdirect-co-za-balance-api-openapi.yml
  format: yaml
  label: Bulk SMS Direct Balance API
  slug: bulksmsdirect-co-za-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksmsdirect-co-za/openapi/bulksmsdirect-co-za-balance-api-openapi.yml
- filename: bulksmsdirect-co-za-bulkmessages-api-openapi.yml
  format: yaml
  label: Bulk SMS Direct Bulk Messages API
  slug: bulksmsdirect-co-za-bulkmessages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bulksmsdirect-co-za/openapi/bulksmsdirect-co-za-bulkmessages-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Bulk SMS Direct Authentication
name_suffix: Authentication
oauth_flows: []
overview: Bulk SMS Direct declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Bulk SMS Direct
provider_slug: bulksmsdirect-co-za
scheme_count: 2
schemes:
- format: Basic BASE64(ClientID:APISecret)
  header: Authorization
  in: header
  name: basicAuth
  quote: 'Sign in with Basic authentication: join your Client ID and API Secret as ClientID:APISecret and Base64-encode them, or swap them for a token that lasts 24 hours.'
  scheme: basic
  type: http
- header: Authorization
  in: header
  lifetime: 24 hours
  name: bearerToken
  note: Token endpoint read from the published Swagger (https://rest.mymobileapi.com/swagger/docs/v3); not called.
  scheme: bearer
  token_endpoint: https://rest.mymobileapi.com/Authentication
  type: http
slug: bulksmsdirect-co-za-authentication
source_filename: bulksmsdirect-co-za-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://bulksmsdirect.co.za/sms-api/\ndocs: https://bulksmsdirect.co.za/sms-api/\nsummary: REST keys (a Client ID and an API Secret) are created in the portal under Settings > API Keys. Requests use HTTP Basic authentication with Base64(ClientID:APISecret), or the credentials are swapped for a token that lasts 24 hours (the published Swagger documents GET/POST /Authentication returning a token). Keys can be deactivated and replaced under Settings > API Keys.\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  in: header\n  header: Authorization\n  format: Basic BASE64(ClientID:APISecret)\n  quote: 'Sign in with Basic authentication: join your Client ID and API Secret as ClientID:APISecret and Base64-encode them, or swap them for a token that lasts 24 hours.'\n- name: bearerToken\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  token_endpoint: https://rest.mymobileapi.com/Authentication\n\
  \  lifetime: 24 hours\n  note: Token endpoint read from the published Swagger (https://rest.mymobileapi.com/swagger/docs/v3); not called.\ncredential_management:\n  create: Settings > API Keys (REST key)\n  rotate: deactivate that key under Settings > API Keys and create a new one\n"
source_yaml_url: https://artifacts.apis.io/bulksmsdirect-co-za/authentication/bulksmsdirect-co-za-authentication.yml
summary_line: 2 schemes
tags:
- Company
- SMS
- Messaging
- Bulk SMS
- South Africa
- OTP
- Notification
- Telecommunications
---
