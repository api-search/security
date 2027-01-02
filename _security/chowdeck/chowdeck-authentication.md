---
anonymous_access: false
api_key_in: []
api_specs:
- filename: chowdeck-openapi-generated.yml
  format: yaml
  label: Chowdeck API
  slug: chowdeck-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chowdeck/openapi/_ae-authored/chowdeck-openapi-generated.yml
auth_types: []
description: Authentication uses a secret API key provided as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Chowdeck Authentication
name_suffix: Authentication
oauth_flows: []
overview: Chowdeck declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Chowdeck
provider_slug: chowdeck
scheme_count: 1
schemes:
- evidence: Include your secret API key in the `Authorization` header of your HTTP requests using the `Bearer` scheme.
  header: Authorization
  how_to_obtain: Your secret API key can be found in your Chowdeck Dashboard under the "API Settings" or "Developers" section.
  location: header
  name: Bearer
  type: http-bearer
slug: chowdeck-authentication
source_filename: chowdeck-authentication.yml
source_heading: Authentication Profile
source_url: https://chowdeck-api.readme.io/docs/authentication.md
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://chowdeck-api.readme.io/docs/authentication.md\nsources:\n- https://chowdeck-api.readme.io/docs/authentication.md\n- https://chowdeck-api.readme.io/reference/authentication-1.md\n- https://chowdeck-api.readme.io/reference/authentication-1\n- https://chowdeck-api.readme.io/reference/create-merchant\ndescription: Authentication uses a secret API key provided as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Include your secret API key in the `Authorization` header of your HTTP requests using the `Bearer` scheme.\n  location: header\n  header: Authorization\n  how_to_obtain: Your secret API key can be found in your Chowdeck Dashboard under the \"API Settings\" or \"Developers\" section.\ndocs: https://chowdeck-api.readme.io/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/chowdeck/authentication/chowdeck-authentication.yml
summary_line: 1 scheme
tags:
- Food Delivery
- Grocery
- Marketplace
- Nigeria
- E-Commerce
---
