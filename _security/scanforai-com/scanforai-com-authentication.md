---
anonymous_access: false
api_key_in: []
api_specs:
- filename: scanforai-com-classes-api-openapi.yml
  format: yaml
  label: ScanForAI Classes API
  slug: scanforai-com-classes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-classes-api-openapi.yml
- filename: scanforai-com-classes-public-api-openapi.yml
  format: yaml
  label: ScanForAI Classes Public API
  slug: scanforai-com-classes-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-classes-public-api-openapi.yml
- filename: scanforai-com-cleanup-api-openapi.yml
  format: yaml
  label: ScanForAI Cleanup API
  slug: scanforai-com-cleanup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-cleanup-api-openapi.yml
- filename: scanforai-com-feedback-api-openapi.yml
  format: yaml
  label: ScanForAI Feedback API
  slug: scanforai-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-feedback-api-openapi.yml
- filename: scanforai-com-health-api-openapi.yml
  format: yaml
  label: ScanForAI Health API
  slug: scanforai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-health-api-openapi.yml
- filename: scanforai-com-injection-api-openapi.yml
  format: yaml
  label: ScanForAI Injection API
  slug: scanforai-com-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-injection-api-openapi.yml
- filename: scanforai-com-ratings-api-openapi.yml
  format: yaml
  label: ScanForAI Ratings API
  slug: scanforai-com-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-ratings-api-openapi.yml
- filename: scanforai-com-report-api-openapi.yml
  format: yaml
  label: ScanForAI Report API
  slug: scanforai-com-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-report-api-openapi.yml
- filename: scanforai-com-scan-api-openapi.yml
  format: yaml
  label: ScanForAI Scan API
  slug: scanforai-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scanforai-com/openapi/scanforai-com-scan-api-openapi.yml
auth_types: []
description: Bearer API keys (prefix `at_sk_`). No OAuth server — there is no OAuth or OpenID metadata on scanforai.com or api.scanforai.com; send the key as a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ScanForAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScanForAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ScanForAI
provider_slug: scanforai-com
scheme_count: 1
schemes:
- evidence: Bearer API keys (prefix `at_sk_`). No OAuth server — there is no OAuth or OpenID metadata on scanforai.com or api.scanforai.com; send the key as a Bearer token.
  header: Authorization
  how_to_obtain: Create a free account, verify email, then create a key at https://app.scanforai.com/keys.
  location: header
  name: Bearer API key
  scopes:
  - read
  - full
  type: http-bearer
slug: scanforai-com-authentication
source_filename: scanforai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://scanforai.com/auth.md
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://scanforai.com/auth.md\nsources:\n- https://scanforai.com/auth.md\ndescription: Bearer API keys (prefix `at_sk_`). No OAuth server — there is no OAuth or OpenID metadata on scanforai.com or api.scanforai.com;\n  send the key as a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer API key\n  evidence: Bearer API keys (prefix `at_sk_`). No OAuth server — there is no OAuth or OpenID metadata on scanforai.com or api.scanforai.com; send\n    the key as a Bearer token.\n  location: header\n  header: Authorization\n  scopes:\n  - read\n  - full\n  how_to_obtain: Create a free account, verify email, then create a key at https://app.scanforai.com/keys.\ndocs: https://scanforai.com/auth.md\n"
source_yaml_url: https://artifacts.apis.io/scanforai-com/authentication/scanforai-com-authentication.yml
summary_line: 1 scheme
tags:
- AI Detection
- Text Analysis
- Privacy-Focused
- Multi-language
---
