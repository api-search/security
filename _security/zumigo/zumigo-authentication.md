---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zumigo-openapi-generated.yml
  format: yaml
  label: Zumigo API
  slug: zumigo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zumigo/openapi/_ae-authored/zumigo-openapi-generated.yml
auth_types: []
description: Authentication uses an API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zumigo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zumigo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zumigo
provider_slug: zumigo
scheme_count: 1
schemes:
- evidence: Your API key is required to authenticate all API requests.
  header: Authorization
  how_to_obtain: Retrieve the API key from your dashboard after signing up.
  location: header
  name: Bearer token
  type: http-bearer
slug: zumigo-authentication
source_filename: zumigo-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.zumigo.com/guides/quickstart.md
source_yaml: "generated: '2026-12-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.zumigo.com/guides/quickstart.md\nsources:\n- https://developers.zumigo.com/guides/quickstart.md\ndescription: Authentication uses an API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Your API key is required to authenticate all API requests.\n  location: header\n  header: Authorization\n  how_to_obtain: Retrieve the API key from your dashboard after signing up.\ndocs: https://developers.zumigo.com/guides/quickstart.md\n"
source_yaml_url: https://artifacts.apis.io/zumigo/authentication/zumigo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Identity Verification
- Fraud Prevention
- KYC
---
