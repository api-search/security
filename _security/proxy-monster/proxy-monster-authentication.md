---
anonymous_access: false
api_key_in: []
api_specs:
- filename: proxy-monster-account-api-openapi.yml
  format: yaml
  label: proxy.monster Account API
  slug: proxy-monster-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-account-api-openapi.yml
- filename: proxy-monster-catalog-and-prices-api-openapi.yml
  format: yaml
  label: proxy.monster Catalog and prices API
  slug: proxy-monster-catalog-and-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-catalog-and-prices-api-openapi.yml
- filename: proxy-monster-invoices-api-openapi.yml
  format: yaml
  label: proxy.monster Invoices API
  slug: proxy-monster-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-invoices-api-openapi.yml
- filename: proxy-monster-orders-api-openapi.yml
  format: yaml
  label: proxy.monster Orders API
  slug: proxy-monster-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-orders-api-openapi.yml
- filename: proxy-monster-reseller-api-openapi.yml
  format: yaml
  label: proxy.monster Reseller API
  slug: proxy-monster-reseller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-reseller-api-openapi.yml
- filename: proxy-monster-services-api-openapi.yml
  format: yaml
  label: proxy.monster Services API
  slug: proxy-monster-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-services-api-openapi.yml
- filename: proxy-monster-system-api-openapi.yml
  format: yaml
  label: proxy.monster System API
  slug: proxy-monster-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-system-api-openapi.yml
- filename: proxy-monster-usage-api-openapi.yml
  format: yaml
  label: proxy.monster Usage API
  slug: proxy-monster-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-usage-api-openapi.yml
- filename: proxy-monster-webhooks-api-openapi.yml
  format: yaml
  label: proxy.monster Webhooks API
  slug: proxy-monster-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proxy-monster/openapi/proxy-monster-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for proxy.monster API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: proxy.monster Authentication
name_suffix: Authentication
oauth_flows: []
overview: proxy.monster declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: proxy.monster
provider_slug: proxy-monster
scheme_count: 1
schemes:
- evidence: Create a token in your dashboard (Developers → API tokens) and send it in the Authorization header. Each token carries scopes
  header: Authorization
  how_to_obtain: Create a token in the dashboard under Developers → API tokens with the read and orders scopes.
  location: header
  name: Bearer
  openapi_scheme: bearerAuth (http bearer, bearerFormat pm_live_…)
  scopes:
  - read
  - orders
  - manage
  - reseller
  token_prefix: pm_live_
  type: http-bearer
slug: proxy-monster-authentication
source_filename: proxy-monster-authentication.yml
source_heading: Authentication Profile
source_url: https://dashboard.proxy.monster/docs/api
source_yaml: "generated: '2026-12-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://dashboard.proxy.monster/docs/api\nsources:\n- https://dashboard.proxy.monster/docs/api\n- https://dashboard.proxy.monster/docs/api/quick-start\ndescription: Authentication schemes for proxy.monster API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Create a token in your dashboard (Developers → API tokens) and send it in the Authorization header. Each token carries scopes\n  location: header\n  header: Authorization\n  scopes:\n  - read\n  - orders\n  - manage\n  - reseller\n  how_to_obtain: Create a token in the dashboard under Developers → API tokens with the read and orders scopes.\n  token_prefix: pm_live_\n  openapi_scheme: bearerAuth (http bearer, bearerFormat pm_live_…)\ndocs: https://dashboard.proxy.monster/docs/api\nnotes:\n- '403 ip_not_allowed: a token can be restricted to IP addresses.'\n- '403 email_not_verified: the e-mail must be confirmed before\
  \ creating API tokens.'\n- GET /health and GET /openapi.json need no token.\n"
source_yaml_url: https://artifacts.apis.io/proxy-monster/authentication/proxy-monster-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Proxies
- Residential Proxies
- Datacenter Proxies
- SOCKS5
- Web Scraping
- MCP
---
