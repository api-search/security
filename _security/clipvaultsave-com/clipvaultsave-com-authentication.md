---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clipvaultsave-com-keys-api-openapi.yml
  format: yaml
  label: ClipVault Keys API
  slug: clipvaultsave-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipvaultsave-com/openapi/clipvaultsave-com-keys-api-openapi.yml
- filename: clipvaultsave-com-parse-api-openapi.yml
  format: yaml
  label: ClipVault Parse API
  slug: clipvaultsave-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipvaultsave-com/openapi/clipvaultsave-com-parse-api-openapi.yml
- filename: clipvaultsave-com-usage-api-openapi.yml
  format: yaml
  label: ClipVault Usage API
  slug: clipvaultsave-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clipvaultsave-com/openapi/clipvaultsave-com-usage-api-openapi.yml
auth_types: []
description: ClipVault API uses either a Bearer token in the Authorization header or an API key in the X-API-Key header.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ClipVault Authentication
name_suffix: Authentication
oauth_flows: []
overview: ClipVault declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ClipVault
provider_slug: clipvaultsave-com
scheme_count: 2
schemes:
- evidence: 'Auth: Authorization: Bearer <key> or X-API-Key: <key> .'
  header: Authorization
  how_to_obtain: Enter your email and we issue a key instantly; the key is shown only once.
  name: Bearer
  type: http-bearer
- evidence: 'Auth: Authorization: Bearer <key> or X-API-Key: <key> .'
  header: X-API-Key
  how_to_obtain: Enter your email and we issue a key instantly; the key is shown only once.
  name: X-API-Key
  type: apiKey
slug: clipvaultsave-com-authentication
source_filename: clipvaultsave-com-authentication.yml
source_heading: Authentication Profile
source_url: https://clipvaultsave.com/api
source_yaml: "generated: '2026-12-15'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://clipvaultsave.com/api\nsources:\n- https://clipvaultsave.com/api\ndescription: ClipVault API uses either a Bearer token in the Authorization header or an API key in the X-API-Key header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Auth: Authorization: Bearer <key> or X-API-Key: <key> .'\n  header: Authorization\n  how_to_obtain: Enter your email and we issue a key instantly; the key is shown only once.\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Auth: Authorization: Bearer <key> or X-API-Key: <key> .'\n  header: X-API-Key\n  how_to_obtain: Enter your email and we issue a key instantly; the key is shown only once.\ndocs: https://clipvaultsave.com/api\n"
source_yaml_url: https://artifacts.apis.io/clipvaultsave-com/authentication/clipvaultsave-com-authentication.yml
summary_line: 2 schemes
tags:
- Video
- Media
- Free
- Resolver
---
