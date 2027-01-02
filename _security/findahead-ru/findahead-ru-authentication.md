---
anonymous_access: false
api_key_in: []
api_specs:
- filename: findahead-ru-analysis-api-openapi.yml
  format: yaml
  label: FindAhead — Avito MCP / Поиск на Авито Analysis API
  slug: findahead-ru-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findahead-ru/openapi/findahead-ru-analysis-api-openapi.yml
- filename: findahead-ru-collections-api-openapi.yml
  format: yaml
  label: FindAhead — Avito MCP / Поиск на Авито Collections API
  slug: findahead-ru-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findahead-ru/openapi/findahead-ru-collections-api-openapi.yml
- filename: findahead-ru-markets-api-openapi.yml
  format: yaml
  label: FindAhead — Avito MCP / Поиск на Авито Markets API
  slug: findahead-ru-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findahead-ru/openapi/findahead-ru-markets-api-openapi.yml
- filename: findahead-ru-monitors-api-openapi.yml
  format: yaml
  label: FindAhead — Avito MCP / Поиск на Авито Monitors API
  slug: findahead-ru-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findahead-ru/openapi/findahead-ru-monitors-api-openapi.yml
- filename: findahead-ru-offerdetails-api-openapi.yml
  format: yaml
  label: FindAhead — Avito MCP / Поиск на Авито Offer Details API
  slug: findahead-ru-offerdetails-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findahead-ru/openapi/findahead-ru-offerdetails-api-openapi.yml
- filename: findahead-ru-sellers-api-openapi.yml
  format: yaml
  label: FindAhead — Avito MCP / Поиск на Авито Sellers API
  slug: findahead-ru-sellers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findahead-ru/openapi/findahead-ru-sellers-api-openapi.yml
- filename: findahead-ru-subscriptions-api-openapi.yml
  format: yaml
  label: FindAhead — Avito MCP / Поиск на Авито Subscriptions API
  slug: findahead-ru-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findahead-ru/openapi/findahead-ru-subscriptions-api-openapi.yml
- filename: findahead-ru-usage-api-openapi.yml
  format: yaml
  label: FindAhead — Avito MCP / Поиск на Авито Usage API
  slug: findahead-ru-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/findahead-ru/openapi/findahead-ru-usage-api-openapi.yml
auth_types: []
description: FindAhead supports unauthenticated guest access and authenticated workspace access using a Bearer token.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FindAhead — Avito MCP / Поиск на Авито Authentication
name_suffix: Authentication
oauth_flows: []
overview: FindAhead — Avito MCP / Поиск на Авито declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FindAhead — Avito MCP / Поиск на Авито
provider_slug: findahead-ru
scheme_count: 1
schemes:
- evidence: Connect to https://findahead.ru/mcp over Streamable HTTP without authentication and call guest_search.
  header: Authorization
  how_to_obtain: Create a key for your workspace under API keys and MCP, then supply it as a Bearer token in the Authorization header.
  location: header
  name: Bearer token
  type: http-bearer
slug: findahead-ru-authentication
source_filename: findahead-ru-authentication.yml
source_heading: Authentication Profile
source_url: https://findahead.ru/en/mcp/
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://findahead.ru/en/mcp/\nsources:\n- https://findahead.ru/en/mcp/\n- https://findahead.ru/en/docs/\ndescription: FindAhead supports unauthenticated guest access and authenticated workspace access using a Bearer token.\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: Connect to https://findahead.ru/mcp over Streamable HTTP without authentication and call guest_search.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key for your workspace under API keys and MCP, then supply it as a Bearer token in the Authorization header.\ndocs: https://findahead.ru/en/mcp/\n"
source_yaml_url: https://artifacts.apis.io/findahead-ru/authentication/findahead-ru-authentication.yml
summary_line: 1 scheme
tags:
- Company
- PriceTracking
- Avito
- Alerts
- API
- MCP
---
