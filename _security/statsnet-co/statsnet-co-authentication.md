---
anonymous_access: false
api_key_in: []
api_specs:
- filename: statsnet-co-company-data-api-openapi.yml
  format: yaml
  label: Statsnet Company data API
  slug: statsnet-co-company-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-company-data-api-openapi.yml
- filename: statsnet-co-company-profile-api-openapi.yml
  format: yaml
  label: Statsnet Company profile API
  slug: statsnet-co-company-profile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-company-profile-api-openapi.yml
- filename: statsnet-co-contacts-api-openapi.yml
  format: yaml
  label: Statsnet Contacts API
  slug: statsnet-co-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-contacts-api-openapi.yml
- filename: statsnet-co-contracts-api-openapi.yml
  format: yaml
  label: Statsnet Contracts API
  slug: statsnet-co-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-contracts-api-openapi.yml
- filename: statsnet-co-export-api-openapi.yml
  format: yaml
  label: Statsnet Export API
  slug: statsnet-co-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-export-api-openapi.yml
- filename: statsnet-co-individuals-api-openapi.yml
  format: yaml
  label: Statsnet Individuals API
  slug: statsnet-co-individuals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-individuals-api-openapi.yml
- filename: statsnet-co-reference-api-openapi.yml
  format: yaml
  label: Statsnet Reference API
  slug: statsnet-co-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-reference-api-openapi.yml
- filename: statsnet-co-relations-api-openapi.yml
  format: yaml
  label: Statsnet Relations API
  slug: statsnet-co-relations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-relations-api-openapi.yml
- filename: statsnet-co-search-api-openapi.yml
  format: yaml
  label: Statsnet Search API
  slug: statsnet-co-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-search-api-openapi.yml
- filename: statsnet-co-us-registry-api-openapi.yml
  format: yaml
  label: Statsnet US registry API
  slug: statsnet-co-us-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/statsnet-co/openapi/statsnet-co-us-registry-api-openapi.yml
auth_types: []
description: Statsnet authenticates API requests with API keys.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Statsnet Authentication
name_suffix: Authentication
oauth_flows: []
overview: Statsnet declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Statsnet
provider_slug: statsnet-co
scheme_count: 1
schemes:
- evidence: "Statsnet authenticates API requests with API keys. A key looks like sk_live_... and can be passed in either of two headers — both are equivalent: \nAuthentication headers \nx-api-key: sk_live_YOUR_KEY"
  header: x-api-key
  how_to_obtain: Create keys in your account settings — up to 10 per account.
  location: header
  name: x-api-key
  type: apiKey
slug: statsnet-co-authentication
source_filename: statsnet-co-authentication.yml
source_heading: Authentication Profile
source_url: https://statsnet.co/docs/overview/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://statsnet.co/docs/overview/authentication\nsources:\n- https://statsnet.co/docs/overview/authentication\n- https://statsnet.co/en/docs/overview/authentication\n- https://statsnet.co/docs/overview/quick-start\n- https://statsnet.co/en/docs/overview/quick-start\ndescription: Statsnet authenticates API requests with API keys.\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: \"Statsnet authenticates API requests with API keys. A key looks like sk_live_... and can be passed in either of two headers — both\\\n    \\ are equivalent: \\nAuthentication headers \\nx-api-key: sk_live_YOUR_KEY\"\n  location: header\n  header: x-api-key\n  how_to_obtain: Create keys in your account settings — up to 10 per account.\nnote: Both headers are equivalent and accept the value \"Bearer sk_live_YOUR_KEY\". 1 extracted row(s) were dropped because their quote was not\n  on the page.\ndocs:\
  \ https://statsnet.co/docs/overview/authentication\n"
source_yaml_url: https://artifacts.apis.io/statsnet-co/authentication/statsnet-co-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Business Verification
- Data
- Risk Assessment
---
