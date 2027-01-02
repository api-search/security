---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ultralig-ht-openapi-generated.yml
  format: yaml
  label: Ultralight SDK Download API
  slug: ultralight-sdk-download-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ultralig-ht/openapi/_ae-authored/ultralig-ht-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Ultralight Authentication
name_suffix: Authentication
oauth_flows: []
overview: Ultralight declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Ultralight
provider_slug: ultralig-ht
scheme_count: 1
schemes:
- description: Optional. Without an Authorization header the SDK download endpoints serve the Free edition; with a key they serve everything the account can download. A request that sends an expired or revoked key gets a 401, never the Free edition in its place.
  env_var_convention: ULTRALIGHT_API_KEY
  format: 'Authorization: Bearer <key>'
  header: Authorization
  key_management: Create a key on the API Keys page of the dashboard (https://ultralig.ht/dashboard/api-keys); any account can, including free ones. Give it a name and a lifetime; it is shown once. Revoke from the same page.
  name: bearerApiKey
  optional: true
  scheme: bearer
  type: http
slug: ultralig-ht-authentication
source_filename: ultralig-ht-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://ultralig.ht/docs/2.0/getting-the-sdk.md\ndocs: https://ultralig.ht/docs/2.0/getting-the-sdk#content-api-keys\nname: Ultralight authentication\nschemes:\n- name: bearerApiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer <key>'\n  optional: true\n  description: Optional. Without an Authorization header the SDK download endpoints serve the Free edition; with a key they serve everything the account can download. A request that sends an expired or revoked key gets a 401, never the Free edition in its place.\n  key_management: Create a key on the API Keys page of the dashboard (https://ultralig.ht/dashboard/api-keys); any account can, including free ones. Give it a name and a lifetime; it is shown once. Revoke from the same page.\n  env_var_convention: ULTRALIGHT_API_KEY\nanonymous_access: true\nnotes:\n- A download redirects to a signed link on another host; wget and curl --location-trusted\
  \ forward the Authorization header to it, so the docs recommend format=json and a second keyless request.\n"
source_yaml_url: https://artifacts.apis.io/ultralig-ht/authentication/ultralig-ht-authentication.yml
summary_line: 1 scheme
tags:
- Company
- HTML Rendering
- Game Development
- SDK
- C++
- Web Kit
- User Interface
- Desktop Apps
---
