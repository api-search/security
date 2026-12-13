---
anonymous_access: false
api_key_in: []
api_specs:
- filename: openwisp-openapi-generated.yml
  format: yaml
  label: OpenWISP API
  slug: openwisp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openwisp/openapi/_ae-authored/openwisp-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OpenWISP Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenWISP declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: OpenWISP
provider_slug: openwisp
scheme_count: 2
schemes:
- description: 'Bearer token obtained by POSTing username and password to /api/v1/users/token/ on the instance; sent as "Authorization: Bearer <token>".'
  name: User token
  scheme: bearer
  token_endpoint: /api/v1/users/token/
  type: http
- description: When browsing the Live Documentation or Browsable Web Interface, session authentication is available by logging in to the Django admin.
  in: cookie
  name: Django session
  source: https://openwisp.io/docs/stable/controller/user/rest-api.html
  type: apiKey
slug: openwisp-authentication
source_filename: openwisp-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: OpenWISP authentication\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://openwisp.io/docs/stable/users/user/rest-api.html\ndocs: https://openwisp.io/docs/stable/users/user/rest-api.html\nschemes:\n- type: http\n  scheme: bearer\n  name: User token\n  description: 'Bearer token obtained by POSTing username and password to /api/v1/users/token/ on the instance; sent as \"Authorization:\n    Bearer <token>\".'\n  token_endpoint: /api/v1/users/token/\n- type: apiKey\n  in: cookie\n  name: Django session\n  description: When browsing the Live Documentation or Browsable Web Interface, session authentication is available by logging\n    in to the Django admin.\n  source: https://openwisp.io/docs/stable/controller/user/rest-api.html\n"
source_yaml_url: https://artifacts.apis.io/openwisp/authentication/openwisp-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Network Management
- Open Source
- OpenWrt
- RADIUS
- Wi-Fi
- IoT
- Self-Hosted
---
