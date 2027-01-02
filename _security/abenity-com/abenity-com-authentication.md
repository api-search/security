---
anonymous_access: false
api_key_in: []
api_specs:
- filename: abenity-com-openapi-generated.yml
  format: yaml
  label: Abenity Member API
  slug: member-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abenity-com/openapi/_ae-authored/abenity-com-openapi-generated.yml
- filename: abenity-com-openapi-generated.yml
  format: yaml
  label: Abenity Perks API
  slug: perks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abenity-com/openapi/_ae-authored/abenity-com-openapi-generated.yml
auth_types:
- apiKey
- signed-encrypted-payload
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Abenity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Abenity secures its APIs with apiKey, signed-encrypted-payload, and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Abenity
provider_slug: abenity-com
scheme_count: 3
schemes:
- api: Abenity Member API
  description: API requests are authenticated by sending three parameters with every request, all found in the Account Settings of the program's Back Office.
  in: body (form-encoded)
  name: member-api-credentials
  parameters:
  - api_username
  - api_password
  - api_key
  type: apiKey
- api: Abenity Member API
  description: The SSO method additionally requires an RSA public key (SSH format) saved in the Back Office; the member Payload is 3DES (CBC) encrypted, the 3DES key is RSA-encrypted with Abenity's public key (Cipher), and an RSA signature over an MD5 hash of the payload is sent as Signature.
  name: member-sso-signature
  type: signed-encrypted-payload
- api: Abenity Perks API
  description: HTTP Basic Authentication; the username (essentially an API key) is requested from the client's Client Executive and the password will always be clientapp.
  name: perks-basic
  scheme: basic
  type: http
slug: abenity-com-authentication
source_filename: abenity-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: searched\nsource:\n- https://abenity.com/developers/api/members\n- https://abenity.com/developers/api/perks\ndocs: https://abenity.com/developers/api/members\nschemes:\n- name: member-api-credentials\n  api: Abenity Member API\n  type: apiKey\n  in: body (form-encoded)\n  parameters: [api_username, api_password, api_key]\n  description: API requests are authenticated by sending three parameters with every request, all found in the Account Settings of the program's Back Office.\n- name: member-sso-signature\n  api: Abenity Member API\n  type: signed-encrypted-payload\n  description: The SSO method additionally requires an RSA public key (SSH format) saved in the Back Office; the member Payload is 3DES (CBC) encrypted, the 3DES key is RSA-encrypted with Abenity's public key (Cipher), and an RSA signature over an MD5 hash of the payload is sent as Signature.\n- name: perks-basic\n  api: Abenity Perks API\n  type: http\n  scheme: basic\n  description:\
  \ HTTP Basic Authentication; the username (essentially an API key) is requested from the client's Client Executive and the password will always be clientapp.\ntransport: TLS v1.2 or higher required; older clients receive HTTP 426 Upgrade Required.\n"
source_yaml_url: https://artifacts.apis.io/abenity-com/authentication/abenity-com-authentication.yml
summary_line: apiKey/signed-encrypted-payload/http · 3 schemes
tags:
- Company
- Employee Perks
- Discounts
- Employee Benefits
- Customer Loyalty
- Single Sign-On
- Rewards
---
