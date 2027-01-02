---
anonymous_access: false
api_key_in: []
api_specs:
- filename: btcmox-com-bitcoin-fee-api-openapi.yml
  format: yaml
  label: BTCMox Bitcoin Fee API
  slug: btcmox-com-bitcoin-fee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-bitcoin-fee-api-openapi.yml
- filename: btcmox-com-catalog-api-openapi.yml
  format: yaml
  label: BTCMox Catalog API
  slug: btcmox-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-catalog-api-openapi.yml
- filename: btcmox-com-health-api-openapi.yml
  format: yaml
  label: BTCMox Health API
  slug: btcmox-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-health-api-openapi.yml
- filename: btcmox-com-page-api-openapi.yml
  format: yaml
  label: BTCMox Page API
  slug: btcmox-com-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-page-api-openapi.yml
- filename: btcmox-com-rates-api-openapi.yml
  format: yaml
  label: BTCMox Rates API
  slug: btcmox-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-rates-api-openapi.yml
- filename: btcmox-com-tools-api-openapi.yml
  format: yaml
  label: BTCMox Tools API
  slug: btcmox-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/btcmox-com/openapi/btcmox-com-tools-api-openapi.yml
auth_types: []
description: Authentication schemes for BTCMox public research API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BTCMox Authentication
name_suffix: Authentication
oauth_flows: []
overview: BTCMox declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BTCMox
provider_slug: btcmox-com
scheme_count: 2
schemes:
- evidence: 'Send exactly one authentication header: Authorization: Bearer YOUR_API_KEY or X-API-Key: YOUR_API_KEY.'
  header: Authorization
  location: header
  name: Authorization Bearer
  type: http-bearer
- evidence: 'Send exactly one authentication header: Authorization: Bearer YOUR_API_KEY or X-API-Key: YOUR_API_KEY.'
  header: X-API-Key
  location: header
  name: X-API-Key
  type: apiKey
slug: btcmox-com-authentication
source_filename: btcmox-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.btcmox.com/api-documentation/#public-research-api
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.btcmox.com/api-documentation/#public-research-api\nsources:\n- https://www.btcmox.com/api-documentation/#public-research-api\ndescription: Authentication schemes for BTCMox public research API\nschemes:\n- type: http-bearer\n  name: Authorization Bearer\n  evidence: 'Send exactly one authentication header: Authorization: Bearer YOUR_API_KEY or X-API-Key: YOUR_API_KEY.'\n  location: header\n  header: Authorization\n- type: apiKey\n  name: X-API-Key\n  evidence: 'Send exactly one authentication header: Authorization: Bearer YOUR_API_KEY or X-API-Key: YOUR_API_KEY.'\n  location: header\n  header: X-API-Key\nnote: Keys are not accepted in URL parameters.\ndocs: https://www.btcmox.com/api-documentation/#public-research-api\n"
source_yaml_url: https://artifacts.apis.io/btcmox-com/authentication/btcmox-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Cryptocurrency
- Research
- Tools
---
