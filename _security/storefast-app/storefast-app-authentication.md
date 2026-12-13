---
anonymous_access: false
api_key_in: []
api_specs:
- filename: storefast-app-openapi-generated.yml
  format: yaml
  label: StoreFast API
  slug: storefast-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storefast-app/openapi/_ae-authored/storefast-app-openapi-generated.yml
auth_types: []
description: StoreFast API authentication uses a bearer token API key.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: StoreFast Authentication
name_suffix: Authentication
oauth_flows: []
overview: StoreFast declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: StoreFast
provider_slug: storefast-app
scheme_count: 1
schemes:
- evidence: 'Copy Authorization: Bearer sf_...'
  header: Authorization
  how_to_obtain: Create a key in Settings under API keys, and send it with every request.
  location: header
  name: Bearer
  type: http-bearer
slug: storefast-app-authentication
source_filename: storefast-app-authentication.yml
source_heading: Authentication Profile
source_url: https://storefast.app/docs/api
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://storefast.app/docs/api\nsources:\n- https://storefast.app/docs/api\n- https://storefast.app/guides/microsoft-store-code-signing\n- https://storefast.app/docs/microsoft-store\n- https://storefast.app/docs/mac-app-store\ndescription: StoreFast API authentication uses a bearer token API key.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Copy Authorization: Bearer sf_...'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in Settings under API keys, and send it with every request.\ndocs: https://storefast.app/docs/api\n"
source_yaml_url: https://artifacts.apis.io/storefast-app/authentication/storefast-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- App Management
- Microsoft Store
- Mac App Store
- Developer Tools
---
