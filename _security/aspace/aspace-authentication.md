---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aspace-openapi-generated.yml
  format: yaml
  label: ASPACE API
  slug: aspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aspace/openapi/_ae-authored/aspace-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ASPACE Authentication
name_suffix: Authentication
oauth_flows: []
overview: ASPACE declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ASPACE
provider_slug: aspace
scheme_count: 1
schemes:
- console: https://www.aspace.company/developers/console/
  description: 'Send the key in the X-API-Key header on every request, file uploads included: the file goes in the multipart body, the key in the header. A key sent as an api_key form field, a query parameter or Basic auth is not read, and the call gets a 401 credential_required.'
  in: header
  key_issuance: Sign up in the developer console (email confirmed with a 6-digit code, no password) and create a key; it is shown once.
  name: X-API-Key
  type: apiKey
slug: aspace-authentication
source_filename: aspace-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ASPACE authentication\ngenerated: '2026-12-21'\nmethod: searched\nsource: https://www.aspace.company/developers/\ndocs: https://www.aspace.company/developers/\nschemes:\n- type: apiKey\n  in: header\n  name: X-API-Key\n  description: \"Send the key in the X-API-Key header on every request, file uploads included: the file goes in the multipart body, the key in the header. A key sent as an api_key form field, a query parameter or Basic auth is not read, and the call gets a 401 credential_required.\"\n  key_issuance: \"Sign up in the developer console (email confirmed with a 6-digit code, no password) and create a key; it is shown once.\"\n  console: https://www.aspace.company/developers/console/\nobserved:\n- url: https://spectral.aspace.company/\n  status: 401\n  body: '{\"detail\":\"This endpoint needs an API key (X-API-Key). Get one at https://aspace.company/developers/\",\"code\":\"credential_required\"}'\n"
source_yaml_url: https://artifacts.apis.io/aspace/authentication/aspace-authentication.yml
summary_line: 1 scheme
tags:
- Agriculture
- Soil
- Farming
- Data Analytics
- Platform
- Company
---
