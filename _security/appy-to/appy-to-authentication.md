---
anonymous_access: false
api_key_in: []
api_specs:
- filename: appy-to-account-api-openapi.yml
  format: yaml
  label: Appy Account API
  slug: appy-to-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-account-api-openapi.yml
- filename: appy-to-api-keys-api-openapi.yml
  format: yaml
  label: Appy API keys API
  slug: appy-to-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-api-keys-api-openapi.yml
- filename: appy-to-apps-api-openapi.yml
  format: yaml
  label: Appy Apps API
  slug: appy-to-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-apps-api-openapi.yml
- filename: appy-to-attribution-api-openapi.yml
  format: yaml
  label: Appy Attribution API
  slug: appy-to-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-attribution-api-openapi.yml
- filename: appy-to-client-api-api-openapi.yml
  format: yaml
  label: Appy Client API
  slug: appy-to-client-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-client-api-api-openapi.yml
- filename: appy-to-domains-api-openapi.yml
  format: yaml
  label: Appy Domains API
  slug: appy-to-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-domains-api-openapi.yml
- filename: appy-to-links-api-openapi.yml
  format: yaml
  label: Appy Links API
  slug: appy-to-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-links-api-openapi.yml
- filename: appy-to-postbacks-api-openapi.yml
  format: yaml
  label: Appy Postbacks API
  slug: appy-to-postbacks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-postbacks-api-openapi.yml
- filename: appy-to-statistics-api-openapi.yml
  format: yaml
  label: Appy Statistics API
  slug: appy-to-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appy-to/openapi/appy-to-statistics-api-openapi.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Appy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Appy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Appy
provider_slug: appy-to
scheme_count: 1
schemes:
- evidence: 'Every request carries one credential as Authorization: Bearer <credential> .'
  header: Authorization
  location: header
  name: Bearer token
  type: http-bearer
slug: appy-to-authentication
source_filename: appy-to-authentication.yml
source_heading: Authentication Profile
source_url: https://appy.to/docs/api
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://appy.to/docs/api\nsources:\n- https://appy.to/docs/api\n- https://appy.to/glossary/app-signing-fingerprint\n- https://github.com/appy-to/appy-ios-sdk/blob/main/QUICKSTART.md\n- https://github.com/appy-to/appy-android-sdk/blob/main/QUICKSTART.md\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Every request carries one credential as Authorization: Bearer <credential> .'\n  location: header\n  header: Authorization\ndocs: https://appy.to/docs/api\n"
source_yaml_url: https://artifacts.apis.io/appy-to/authentication/appy-to-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Deep Links
- Smart Links
- QR Codes
- Marketing
- Analytics
---
