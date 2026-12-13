---
anonymous_access: false
api_key_in: []
api_specs:
- filename: regtail-com-account-api-openapi.yml
  format: yaml
  label: RegTail Account API
  slug: regtail-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-account-api-openapi.yml
- filename: regtail-com-checks-api-openapi.yml
  format: yaml
  label: RegTail Checks API
  slug: regtail-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-checks-api-openapi.yml
- filename: regtail-com-mot-index-api-openapi.yml
  format: yaml
  label: RegTail MOT Index API
  slug: regtail-com-mot-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-mot-index-api-openapi.yml
- filename: regtail-com-sandbox-api-openapi.yml
  format: yaml
  label: RegTail Sandbox API
  slug: regtail-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regtail-com/openapi/regtail-com-sandbox-api-openapi.yml
auth_types: []
description: Authentication methods for RegTail as described on https://regtail.com/auth.md
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: RegTail Authentication
name_suffix: Authentication
oauth_flows: []
overview: RegTail declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: RegTail
provider_slug: regtail-com
scheme_count: 2
schemes:
- evidence: 'For the REST API, send `Authorization: Bearer <key>` or `X-API-Key: <key>`.'
  header: Authorization
  how_to_obtain: Sign in at regtail.com and create an API key in the account panel under API keys.
  location: header
  name: API Key
  type: apiKey
- evidence: 'For the REST API, send `Authorization: Bearer <key>` or `X-API-Key: <key>`.'
  header: X-API-Key
  how_to_obtain: Sign in at regtail.com and create an API key in the account panel under API keys.
  location: header
  name: API Key (X-API-Key)
  type: apiKey
slug: regtail-com-authentication
source_filename: regtail-com-authentication.yml
source_heading: Authentication Profile
source_url: https://regtail.com/auth.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://regtail.com/auth.md\nsources:\n- https://regtail.com/auth.md\ndescription: Authentication methods for RegTail as described on https://regtail.com/auth.md\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: 'For the REST API, send `Authorization: Bearer <key>` or `X-API-Key: <key>`.'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in at regtail.com and create an API key in the account panel under API keys.\n- type: apiKey\n  name: API Key (X-API-Key)\n  evidence: 'For the REST API, send `Authorization: Bearer <key>` or `X-API-Key: <key>`.'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Sign in at regtail.com and create an API key in the account panel under API keys.\ndocs: https://regtail.com/auth.md\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/regtail-com/authentication/regtail-com-authentication.yml
summary_line: 2 schemes
tags:
- MOT
- Used Car History
- Vehicle Checks
---
