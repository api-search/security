---
anonymous_access: false
api_key_in: []
api_specs:
- filename: currencycore-ai-api-openapi.yml
  format: yaml
  label: CurrencyCore AI API
  slug: currencycore-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-ai-api-openapi.yml
- filename: currencycore-analytics-api-openapi.yml
  format: yaml
  label: CurrencyCore Analytics API
  slug: currencycore-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-analytics-api-openapi.yml
- filename: currencycore-conversion-api-openapi.yml
  format: yaml
  label: CurrencyCore Conversion API
  slug: currencycore-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-conversion-api-openapi.yml
- filename: currencycore-currencycore-api-openapi.yml
  format: yaml
  label: CurrencyCore Currency Core API
  slug: currencycore-currencycore-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-currencycore-api-openapi.yml
- filename: currencycore-history-api-openapi.yml
  format: yaml
  label: CurrencyCore History API
  slug: currencycore-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-history-api-openapi.yml
- filename: currencycore-purchasing-power-parity-api-openapi.yml
  format: yaml
  label: CurrencyCore Purchasing power parity API
  slug: currencycore-purchasing-power-parity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-purchasing-power-parity-api-openapi.yml
- filename: currencycore-rates-api-openapi.yml
  format: yaml
  label: CurrencyCore Rates API
  slug: currencycore-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-rates-api-openapi.yml
- filename: currencycore-reference-data-api-openapi.yml
  format: yaml
  label: CurrencyCore Reference data API
  slug: currencycore-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/currencycore/openapi/currencycore-reference-data-api-openapi.yml
auth_types: []
description: Authentication schemes for CurrencyCore API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CurrencyCore Authentication
name_suffix: Authentication
oauth_flows: []
overview: CurrencyCore declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: CurrencyCore
provider_slug: currencycore
scheme_count: 3
schemes:
- evidence: Use either a bearer token in Authorization (recommended) or the x-api-key header.
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- evidence: Use either a bearer token in Authorization (recommended) or the x-api-key header.
  header: x-api-key
  location: header
  name: x-api-key
  type: apiKey
- evidence: The client stores the credential and sends it as a bearer token on MCP requests.
  header: Authorization
  how_to_obtain: Sign in through the browser, choose an organization, and approve the connection; the client receives a bearer token.
  location: header
  name: MCP OAuth
  type: oauth2
slug: currencycore-authentication
source_filename: currencycore-authentication.yml
source_heading: Authentication Profile
source_url: https://currency-core.com/docs/authentication/
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://currency-core.com/docs/authentication/\nsources:\n- https://currency-core.com/docs/authentication/\n- https://currency-core.com/docs/authentication/\n- https://currency-core.com/docs/guides/security/\n- https://currency-core.com/docs/mcp-oauth/\ndescription: Authentication schemes for CurrencyCore API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Use either a bearer token in Authorization (recommended) or the x-api-key header.\n  location: header\n  header: Authorization\n- type: apiKey\n  name: x-api-key\n  evidence: Use either a bearer token in Authorization (recommended) or the x-api-key header.\n  location: header\n  header: x-api-key\n- type: oauth2\n  name: MCP OAuth\n  evidence: The client stores the credential and sends it as a bearer token on MCP requests.\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in through the browser, choose\
  \ an organization, and approve the connection; the client receives a bearer token.\ndocs: https://currency-core.com/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/currencycore/authentication/currencycore-authentication.yml
summary_line: 3 schemes
tags:
- Finance
- Currency
- Exchange
- Analytics
---
