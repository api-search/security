---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tizeti-openapi-generated.yml
  format: yaml
  label: Wificall Developer API
  slug: wificall-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tizeti/openapi/_ae-authored/tizeti-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Tizeti Authentication
name_suffix: Authentication
oauth_flows: []
overview: Tizeti declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Tizeti
provider_slug: tizeti
scheme_count: 1
schemes:
- format: 'Authorization: Bearer {Token}'
  header: Authorization
  in: header
  name: bearer
  note: Token is a JWT-shaped string returned as _token by POST /developers/v1/wificall/signin. No OAuth, scopes, API-key issuance or key rotation is documented.
  obtained_from: post_developers_v1_wificall_signin
  scheme: bearer
  type: http
slug: tizeti-authentication
source_filename: tizeti-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://wificall.ng/documentation.html\ndocs: https://wificall.ng/documentation.html\nsummary: Every Wificall Developer API request carries an Authorization Bearer token. The token is the _token value returned by the documented sign-in operation (email + password); the docs state \"Token Required Get your token from the login API\".\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer {Token}'\n  obtained_from: post_developers_v1_wificall_signin\n  note: Token is a JWT-shaped string returned as _token by POST /developers/v1/wificall/signin. No OAuth, scopes, API-key issuance or key rotation is documented.\n"
source_yaml_url: https://artifacts.apis.io/tizeti/authentication/tizeti-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Internet Service Provider
- Telecommunications
- Wi-Fi
- VoIP
- Voice Calls
- OTP
- Nigeria
- Africa
---
