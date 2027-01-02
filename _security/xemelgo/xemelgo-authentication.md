---
anonymous_access: false
api_key_in: []
api_specs:
- filename: xemelgo-asset-api-openapi.yml
  format: yaml
  label: Xemelgo Asset API
  slug: xemelgo-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xemelgo/openapi/xemelgo-asset-api-openapi.yml
- filename: xemelgo-inventory-api-openapi.yml
  format: yaml
  label: Xemelgo Inventory API
  slug: xemelgo-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xemelgo/openapi/xemelgo-inventory-api-openapi.yml
- filename: xemelgo-package-api-openapi.yml
  format: yaml
  label: Xemelgo Package API
  slug: xemelgo-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xemelgo/openapi/xemelgo-package-api-openapi.yml
- filename: xemelgo-workorder-api-openapi.yml
  format: yaml
  label: Xemelgo Workorder API
  slug: xemelgo-workorder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xemelgo/openapi/xemelgo-workorder-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Xemelgo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Xemelgo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Xemelgo
provider_slug: xemelgo
scheme_count: 1
schemes:
- evidence: All Xemelgo GraphQL and REST APIs are authenticated. Before calling any API, obtain an IdToken from the Login REST API and send it as the Authorization header on every request.
  header: Authorization
  how_to_obtain: POST https://rest.api.xemelgo.com/login with base64‑encoded email and password to receive an IdToken
  location: header
  name: IdToken
  type: http-bearer
slug: xemelgo-authentication
source_filename: xemelgo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.xemelgo.com/api/Authentication
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.xemelgo.com/api/Authentication\nsources:\n- https://docs.xemelgo.com/api/Authentication\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: IdToken\n  evidence: All Xemelgo GraphQL and REST APIs are authenticated. Before calling any API, obtain an IdToken from the Login REST API and send it\n    as the Authorization header on every request.\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://rest.api.xemelgo.com/login with base64‑encoded email and password to receive an IdToken\ndocs: https://docs.xemelgo.com/api/Authentication\n"
source_yaml_url: https://artifacts.apis.io/xemelgo/authentication/xemelgo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- RFID
- Supply Chain
- Manufacturing
- Inventory
- Asset Tracking
- IoT
- GraphQL
- Webhook
---
