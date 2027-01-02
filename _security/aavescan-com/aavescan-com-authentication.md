---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aavescan-com-openapi-generated.yml
  format: yaml
  label: Aavescan API
  slug: aavescan-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aavescan-com/openapi/_ae-authored/aavescan-com-openapi-generated.yml
auth_types:
- apiKey
description: Authentication schemes for Aavescan API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Aavescan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aavescan secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Aavescan
provider_slug: aavescan-com
scheme_count: 2
schemes:
- evidence: Send it in the X-API-Key header or the apiKey query parameter.
  header: X-API-Key
  how_to_obtain: Sign in to your Aavescan account with a verified email. Select Create API key and copy the key when it appears.
  location: header
  name: API key
  type: apiKey
- evidence: Send it in the X-API-Key header or the apiKey query parameter.
  how_to_obtain: Sign in to your Aavescan account with a verified email. Select Create API key and copy the key when it appears.
  location: query
  name: API key (query parameter)
  parameter: apiKey
  type: apiKey
slug: aavescan-com-authentication
source_filename: aavescan-com-authentication.yml
source_heading: Authentication Profile
source_url: https://aavescan.com/api/docs/api-key
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://aavescan.com/api/docs/api-key\nsources:\n- https://aavescan.com/api/docs/api-key\n- https://aavescan.com/api/docs/incentives\ndescription: Authentication schemes for Aavescan API\nschemes:\n- type: apiKey\n  name: API key\n  evidence: Send it in the X-API-Key header or the apiKey query parameter.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Sign in to your Aavescan account with a verified email. Select Create\n    API key and copy the key when it appears.\n- type: apiKey\n  name: API key (query parameter)\n  evidence: Send it in the X-API-Key header or the apiKey query parameter.\n  location: query\n  how_to_obtain: Sign in to your Aavescan account with a verified email. Select Create\n    API key and copy the key when it appears.\n  parameter: apiKey\ndocs: https://aavescan.com/api/docs/api-key\n"
source_yaml_url: https://artifacts.apis.io/aavescan-com/authentication/aavescan-com-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- DeFi
- Aave
- Crypto
- Market Data
- Interest Rates
- Lending
---
