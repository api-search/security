---
anonymous_access: false
api_key_in: []
api_specs:
- filename: hoppscotch-openapi-generated.yml
  format: yaml
  label: Hoppscotch API
  slug: hoppscotch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hoppscotch/openapi/_ae-authored/hoppscotch-openapi-generated.yml
auth_types: []
description: Authentication schemes published on Hoppscotch documentation
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Hoppscotch Authentication
name_suffix: Authentication
oauth_flows: []
overview: Hoppscotch declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Hoppscotch
provider_slug: hoppscotch
scheme_count: 1
schemes:
- evidence: Now open the Authorization tab and select `Bearer` from the dropdown list.
  header: Authorization
  how_to_obtain: Generate a personal access token (e.g., from GitHub or Hoppscotch) and copy it to a variable, then reference it in the Bearer token field.
  location: header
  name: Bearer
  type: http-bearer
slug: hoppscotch-authentication
source_filename: hoppscotch-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.hoppscotch.io/documentation/getting-started/rest/auth-tokens.md
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.hoppscotch.io/documentation/getting-started/rest/auth-tokens.md\nsources:\n- https://docs.hoppscotch.io/documentation/getting-started/rest/auth-tokens.md\n- https://docs.hoppscotch.io/documentation/features/pat.md\n- https://docs.hoppscotch.io/documentation/getting-started/introduction.md\n- https://docs.hoppscotch.io/documentation/getting-started/quick-start.md\ndescription: Authentication schemes published on Hoppscotch documentation\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Now open the Authorization tab and select `Bearer` from the dropdown list.\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a personal access token (e.g., from GitHub or Hoppscotch) and copy it to a variable, then reference it in the Bearer\n    token field.\nnote: No OAuth2, apiKey, http-basic, jwt, hmac, mtls, or other schemes were found in the provided\
  \ pages.\ndocs: https://docs.hoppscotch.io/documentation/getting-started/rest/auth-tokens.md\n"
source_yaml_url: https://artifacts.apis.io/hoppscotch/authentication/hoppscotch-authentication.yml
summary_line: 1 scheme
tags:
- API Testing
- Clients
- GraphQL
- Open Source
- Platform
- REST
- WebSocket
---
