---
anonymous_access: false
api_key_in: []
api_specs:
- filename: osintverse-com-api-openapi.json
  format: json
  label: OSINTverse API API
  slug: osintverse-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/osintverse-com/openapi/_original/osintverse-com-api-openapi.json
auth_types: []
description: Authentication methods as documented on OSINTverse pages.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: OSINTverse Authentication
name_suffix: Authentication
oauth_flows: []
overview: OSINTverse declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: OSINTverse
provider_slug: osintverse-com
scheme_count: 2
schemes:
- evidence: Authenticated endpoints require an API key in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: Create keys in Dashboard → API keys or run `npx osintverse login` which uses the device authorization flow to issue an `ov_` key.
  location: header
  name: API key
  type: apiKey
- authorize_url: https://osintverse.com/api/auth/device/code
  evidence: Sign people in from a terminal or a device without a browser redirect, using the OAuth device authorization grant (RFC 8628).
  flows:
  - device_code
  how_to_obtain: Register an app on Dashboard → Developer, then request a device code via POST to https://osintverse.com/api/auth/device/code and poll the token endpoint.
  name: Device authorization grant
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_url: https://osintverse.com/api/auth/oauth2/token
  type: oauth2
slug: osintverse-com-authentication
source_filename: osintverse-com-authentication.yml
source_heading: Authentication Profile
source_url: https://osintverse.com/docs/authentication.md
source_yaml: "generated: '2026-11-20'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://osintverse.com/docs/authentication.md\nsources:\n- https://osintverse.com/docs/authentication.md\n- https://osintverse.com/docs/oauth/device-flow.md\n- https://osintverse.com/docs/oauth.md\n- https://osintverse.com/docs/oauth/quick-start.md\ndescription: Authentication methods as documented on OSINTverse pages.\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Authenticated endpoints require an API key in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create keys in Dashboard → API keys or run `npx osintverse login` which uses the device authorization flow to issue an `ov_`\n    key.\n- type: oauth2\n  name: Device authorization grant\n  evidence: Sign people in from a terminal or a device without a browser redirect, using the OAuth device authorization grant (RFC 8628).\n  flows:\n  - device_code\n  token_url: https://osintverse.com/api/auth/oauth2/token\n\
  \  authorize_url: https://osintverse.com/api/auth/device/code\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  how_to_obtain: Register an app on Dashboard → Developer, then request a device code via POST to https://osintverse.com/api/auth/device/code\n    and poll the token endpoint.\ndocs: https://osintverse.com/docs/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/osintverse-com/authentication/osintverse-com-authentication.yml
summary_line: 2 schemes
tags:
- OSINT
- Security
- Investigations
- Automation
- Data
---
