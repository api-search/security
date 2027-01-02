---
anonymous_access: false
api_key_in: []
api_specs:
- filename: screenveritai-com-account-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Account API
  slug: screenveritai-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-account-api-openapi.yml
- filename: screenveritai-com-api-keys-api-openapi.yml
  format: yaml
  label: ScreenVeritAI API Keys API
  slug: screenveritai-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-api-keys-api-openapi.yml
- filename: screenveritai-com-batch-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Batch API
  slug: screenveritai-com-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-batch-api-openapi.yml
- filename: screenveritai-com-business-verification-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Business Verification API
  slug: screenveritai-com-business-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-business-verification-api-openapi.yml
- filename: screenveritai-com-coverage-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Coverage API
  slug: screenveritai-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-coverage-api-openapi.yml
- filename: screenveritai-com-crypto-address-screening-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Crypto Address Screening API
  slug: screenveritai-com-crypto-address-screening-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-crypto-address-screening-api-openapi.yml
- filename: screenveritai-com-health-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Health API
  slug: screenveritai-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-health-api-openapi.yml
- filename: screenveritai-com-search-api-openapi.yml
  format: yaml
  label: ScreenVeritAI Search API
  slug: screenveritai-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/screenveritai-com/openapi/screenveritai-com-search-api-openapi.yml
auth_types: []
description: Authentication for the ScreenVeritAI API uses a scoped API key sent in the X-API-Key header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ScreenVeritAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScreenVeritAI declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ScreenVeritAI
provider_slug: screenveritai-com
scheme_count: 1
schemes:
- evidence: Send it through X-API-Key; never place it in browser code.
  header: X-API-Key
  how_to_obtain: Create a scoped API key in the dashboard with search:write and search:read permissions.
  location: header
  name: X-API-Key
  type: apiKey
slug: screenveritai-com-authentication
source_filename: screenveritai-com-authentication.yml
source_heading: Authentication Profile
source_url: https://screenveritai.com/en/dashboard/api-keys
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://screenveritai.com/en/dashboard/api-keys\nsources:\n- https://screenveritai.com/en/dashboard/api-keys\n- https://screenveritai.com/en/developers/quickstart\n- https://screenveritai.com/en/auth?mode=signup&from=%2Fen%2Fdevelopers%2Freference&placement=header-menu\n- https://screenveritai.com/en/auth?from=%2Fen%2Fdevelopers%2Freference\ndescription: Authentication for the ScreenVeritAI API uses a scoped API key sent in the X-API-Key header.\nschemes:\n- type: apiKey\n  name: X-API-Key\n  evidence: Send it through X-API-Key; never place it in browser code.\n  location: header\n  header: X-API-Key\n  how_to_obtain: Create a scoped API key in the dashboard with search:write and search:read permissions.\nnote: No other authentication methods (OAuth2, http-bearer, etc.) are documented on the provided pages.\ndocs: https://screenveritai.com/en/dashboard/api-keys\n"
source_yaml_url: https://artifacts.apis.io/screenveritai-com/authentication/screenveritai-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- RegTech
- Sanctions
- Compliance
- Screening
---
