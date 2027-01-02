---
anonymous_access: false
api_key_in: []
api_specs:
- filename: flextock-openapi-generated.yml
  format: yaml
  label: Flextock API
  slug: flextock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flextock/openapi/_ae-authored/flextock-openapi-generated.yml
auth_types: []
description: Authentication for the Flextock External API uses a bearer token obtained via a custom login endpoint.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Flextock Authentication
name_suffix: Authentication
oauth_flows: []
overview: Flextock declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Flextock
provider_slug: flextock
scheme_count: 1
schemes:
- evidence: 'Send as `Authorization: Bearer <access>` on every other request.'
  header: Authorization
  how_to_obtain: POST https://api.flextock.com/base/auth/ with JSON body containing username, password and key to receive an access token.
  location: header
  name: Bearer
  type: http-bearer
slug: flextock-authentication
source_filename: flextock-authentication.yml
source_heading: Authentication Profile
source_url: https://help.flextock.com/getting-started.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.flextock.com/getting-started.md\nsources:\n- https://help.flextock.com/getting-started.md\n- https://help.flextock.com/external-integration/getting-started.md\ndescription: Authentication for the Flextock External API uses a bearer token obtained via a custom login endpoint.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Send as `Authorization: Bearer <access>` on every other request.'\n  location: header\n  header: Authorization\n  how_to_obtain: POST https://api.flextock.com/base/auth/ with JSON body containing username, password and key to receive an access token.\ndocs: https://help.flextock.com/getting-started.md\n"
source_yaml_url: https://artifacts.apis.io/flextock/authentication/flextock-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fulfilment
- Logistics
- Middle East
- Africa
---
