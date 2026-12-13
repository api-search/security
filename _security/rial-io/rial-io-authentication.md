---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rial-io-audits-api-openapi.yml
  format: yaml
  label: Rial Audits API
  slug: rial-io-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-audits-api-openapi.yml
- filename: rial-io-credits-api-openapi.yml
  format: yaml
  label: Rial Credits API
  slug: rial-io-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-credits-api-openapi.yml
- filename: rial-io-databases-api-openapi.yml
  format: yaml
  label: Rial Databases API
  slug: rial-io-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-databases-api-openapi.yml
- filename: rial-io-templates-api-openapi.yml
  format: yaml
  label: Rial Templates API
  slug: rial-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-templates-api-openapi.yml
- filename: rial-io-verifications-api-openapi.yml
  format: yaml
  label: Rial Verifications API
  slug: rial-io-verifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rial-io/openapi/rial-io-verifications-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rial Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rial declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rial
provider_slug: rial-io
scheme_count: 1
schemes:
- evidence: 'Authorization: Bearer rk_secret_...'
  header: Authorization
  how_to_obtain: 'Create both in the dashboard: Settings → API.'
  location: header
  name: Secret key
  type: http-bearer
slug: rial-io-authentication
source_filename: rial-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.rial.io/authentication.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.rial.io/authentication.md\nsources:\n- https://docs.rial.io/authentication.md\n- https://docs.rial.io/quickstart.md\nschemes:\n- type: http-bearer\n  name: Secret key\n  evidence: 'Authorization: Bearer rk_secret_...'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Create both in the dashboard: Settings → API.'\ndocs: https://docs.rial.io/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/rial-io/authentication/rial-io-authentication.yml
summary_line: 1 scheme
tags:
- Photo Verification
- SDK
- AI Detection
- Security
- Company
---
