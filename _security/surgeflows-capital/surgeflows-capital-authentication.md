---
anonymous_access: false
api_key_in: []
api_specs:
- filename: surgeflows-capital-companies-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Companies API
  slug: surgeflows-capital-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-companies-api-openapi.yml
- filename: surgeflows-capital-meta-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Meta API
  slug: surgeflows-capital-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-meta-api-openapi.yml
- filename: surgeflows-capital-signature-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Signature API
  slug: surgeflows-capital-signature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-signature-api-openapi.yml
- filename: surgeflows-capital-snapshots-api-openapi.yml
  format: yaml
  label: SurgeFlow Public Data API Snapshots API
  slug: surgeflows-capital-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/surgeflows-capital/openapi/surgeflows-capital-snapshots-api-openapi.yml
auth_types: []
description: SurgeFlow uses a bearer token passed in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SurgeFlow Public Data API Authentication
name_suffix: Authentication
oauth_flows: []
overview: SurgeFlow Public Data API declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SurgeFlow Public Data API
provider_slug: surgeflows-capital
scheme_count: 1
schemes:
- evidence: 'curl -H "Authorization: Bearer sf_live_..." "https://surgeflows.capital/api/v1/markets/us/screen?limit=50"'
  header: Authorization
  how_to_obtain: Developer API keys are created and managed on your account page.
  location: header
  name: Bearer Token
  type: http-bearer
slug: surgeflows-capital-authentication
source_filename: surgeflows-capital-authentication.yml
source_heading: Authentication Profile
source_url: https://surgeflows.capital/developers#api-key
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://surgeflows.capital/developers#api-key\nsources:\n- https://surgeflows.capital/developers#api-key\ndescription: SurgeFlow uses a bearer token passed in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'curl -H \"Authorization: Bearer sf_live_...\" \"https://surgeflows.capital/api/v1/markets/us/screen?limit=50\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Developer API keys are created and managed on your account page.\ndocs: https://surgeflows.capital/developers#api-key\n"
source_yaml_url: https://artifacts.apis.io/surgeflows-capital/authentication/surgeflows-capital-authentication.yml
summary_line: 1 scheme
tags:
- Stock Research
- Market Data
- Institutional Ownership
- Macro Indicators
- Factor Models
---
