---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sightradar-com-api-keys-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API API Keys API
  slug: sightradar-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-api-keys-api-openapi.yml
- filename: sightradar-com-batch-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Batch API
  slug: sightradar-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-batch-api-openapi.yml
- filename: sightradar-com-collections-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Collections API
  slug: sightradar-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-collections-api-openapi.yml
- filename: sightradar-com-faces-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Faces API
  slug: sightradar-com-faces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-faces-api-openapi.yml
- filename: sightradar-com-health-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Health API
  slug: sightradar-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-health-api-openapi.yml
- filename: sightradar-com-profile-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Profile API
  slug: sightradar-com-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-profile-api-openapi.yml
- filename: sightradar-com-selfies-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Selfies API
  slug: sightradar-com-selfies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-selfies-api-openapi.yml
- filename: sightradar-com-wallet-usage-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Wallet & Usage API
  slug: sightradar-com-wallet-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-wallet-usage-api-openapi.yml
- filename: sightradar-com-webhooks-api-openapi.yml
  format: yaml
  label: SightRadar Face Recognition API Webhooks API
  slug: sightradar-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sightradar-com/openapi/sightradar-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication for SightRadar API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SightRadar Face Recognition API Authentication
name_suffix: Authentication
oauth_flows: []
overview: SightRadar Face Recognition API declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SightRadar Face Recognition API
provider_slug: sightradar-com
scheme_count: 1
schemes:
- evidence: 'All `/v1/*` endpoints require an API key sent as a Bearer token:'
  header: Authorization
  how_to_obtain: Create keys in the console under API Keys; the plaintext key is shown once and used as the Bearer token.
  location: header
  name: Authorization
  type: http-bearer
slug: sightradar-com-authentication
source_filename: sightradar-com-authentication.yml
source_heading: Authentication Profile
source_url: https://sightradar.com/docs/authentication
source_yaml: "generated: '2026-12-06'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sightradar.com/docs/authentication\nsources:\n- https://sightradar.com/docs/authentication\n- https://sightradar.com/docs/authentication.md\n- https://sightradar.com/docs/quickstart\n- https://sightradar.com/docs/free-api\ndescription: Authentication for SightRadar API\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'All `/v1/*` endpoints require an API key sent as a Bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create keys in the console under API Keys; the plaintext key is shown once and used as the Bearer token.\nnote: No OAuth2, API key in query/body, or other authentication schemes are documented.\ndocs: https://sightradar.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/sightradar-com/authentication/sightradar-com-authentication.yml
summary_line: 1 scheme
tags:
- Face Recognition
- Artificial Intelligence
- Computer Vision
- Photo Search
- Verification
- Pricing
---
