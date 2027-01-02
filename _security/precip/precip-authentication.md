---
anonymous_access: false
api_key_in: []
api_specs:
- filename: precip-account-organizations-api-openapi.yml
  format: yaml
  label: Precip Account & Organizations API
  slug: precip-account-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-account-organizations-api-openapi.yml
- filename: precip-alert-rules-api-openapi.yml
  format: yaml
  label: Precip Alert Rules API
  slug: precip-alert-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-alert-rules-api-openapi.yml
- filename: precip-atmospheric-data-api-openapi.yml
  format: yaml
  label: Precip Atmospheric Data API
  slug: precip-atmospheric-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-atmospheric-data-api-openapi.yml
- filename: precip-bulk-export-api-openapi.yml
  format: yaml
  label: Precip Bulk Export API
  slug: precip-bulk-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-bulk-export-api-openapi.yml
- filename: precip-embed-widgets-api-openapi.yml
  format: yaml
  label: Precip Embed Widgets API
  slug: precip-embed-widgets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-embed-widgets-api-openapi.yml
- filename: precip-forecast-api-openapi.yml
  format: yaml
  label: Precip Forecast API
  slug: precip-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-forecast-api-openapi.yml
- filename: precip-map-services-api-openapi.yml
  format: yaml
  label: Precip Map Services API
  slug: precip-map-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-map-services-api-openapi.yml
- filename: precip-mcp-servers-api-openapi.yml
  format: yaml
  label: Precip MCP Servers API
  slug: precip-mcp-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-mcp-servers-api-openapi.yml
- filename: precip-pay-per-use-x402-api-openapi.yml
  format: yaml
  label: Precip Pay-per-use (x402) API
  slug: precip-pay-per-use-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-pay-per-use-x402-api-openapi.yml
- filename: precip-precipitation-data-api-openapi.yml
  format: yaml
  label: Precip Precipitation Data API
  slug: precip-precipitation-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-precipitation-data-api-openapi.yml
- filename: precip-saved-locations-api-openapi.yml
  format: yaml
  label: Precip Saved Locations API
  slug: precip-saved-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-saved-locations-api-openapi.yml
- filename: precip-soil-data-api-openapi.yml
  format: yaml
  label: Precip Soil Data API
  slug: precip-soil-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-soil-data-api-openapi.yml
- filename: precip-webhooks-api-openapi.yml
  format: yaml
  label: Precip Webhooks API
  slug: precip-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precip/openapi/precip-webhooks-api-openapi.yml
auth_types: []
description: Precip API uses an API key that can be sent as a Bearer token in the Authorization header or as a query parameter named apiKey.
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Precip Authentication
name_suffix: Authentication
oauth_flows: []
overview: Precip declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: Precip
provider_slug: precip
scheme_count: 4
schemes:
- evidence: 'Pass your key in the Authorization header ( Authorization: Bearer YOUR_API_KEY ).'
  header: Authorization
  how_to_obtain: 'Commercial API plans (Starter, Growth, Enterprise): Choose a plan, then copy your API key from My Subscriptions. Personal use (included with any Precip app plan): Open the Precip app → Settings → API & AI assistants to copy your personal key.'
  location: header
  name: Bearer
  type: http-bearer
- evidence: For clients that can't set custom headers (such as ArcGIS, QGIS, or browser map tile layers), pass ?apiKey=YOUR_API_KEY in the query string instead.
  how_to_obtain: 'Commercial API plans (Starter, Growth, Enterprise): Choose a plan, then copy your API key from My Subscriptions. Personal use (included with any Precip app plan): Open the Precip app → Settings → API & AI assistants to copy your personal key.'
  location: query
  name: apiKey
  type: apiKey
- applies_to: https://api.precip.ai/mcp
  authorization_servers:
  - https://ent-api.precip.ai
  docs: https://api-docs.precip.ai/mcp
  evidence: 'WWW-Authenticate: Bearer realm="Precip MCP", resource_metadata="https://api.precip.ai/.well-known/oauth-protected-resource/mcp"; protected-resource document lists authorization_servers https://ent-api.precip.ai and scopes_supported mcp:tools (probed 2026-12-23).'
  how_to_obtain: The first time you connect, your assistant opens a Precip sign-in page (Google, Apple, Microsoft, or email), then choose Allow.
  location: header
  name: Precip MCP sign-in
  scopes:
  - mcp:tools
  type: oauth2
- applies_to: https://api.precip.ai/x402/* and https://api.precip.ai/mcp-x402
  docs: https://api-docs.precip.ai/on-demand-x402
  evidence: No API key or subscription required; 402 Payment Required with the price in the payment-required header, paid in USDC on Base or Monad.
  name: Pay-per-use
  type: x402
slug: precip-authentication
source_filename: precip-authentication.yml
source_heading: Authentication Profile
source_url: https://api-docs.precip.ai/subscriptions
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://api-docs.precip.ai/subscriptions\nsources:\n- https://api-docs.precip.ai/subscriptions\n- https://api-docs.precip.ai/getting-started\n- https://api-docs.precip.ai/mcp\n- https://api-docs.precip.ai/on-demand-x402\ndescription: Precip API uses an API key that can be sent as a Bearer token in the Authorization header or as a query parameter named apiKey.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Pass your key in the Authorization header ( Authorization: Bearer YOUR_API_KEY ).'\n  location: header\n  header: Authorization\n  how_to_obtain: 'Commercial API plans (Starter, Growth, Enterprise): Choose a plan, then copy your API key from My Subscriptions. Personal use (included with any Precip app plan): Open the Precip app →\n    Settings → API & AI assistants to copy your personal key.'\n- type: apiKey\n  name: apiKey\n  evidence: For clients that can't set\
  \ custom headers (such as ArcGIS, QGIS, or browser map tile layers), pass ?apiKey=YOUR_API_KEY in the query string instead.\n  location: query\n  how_to_obtain: 'Commercial API plans (Starter, Growth, Enterprise): Choose a plan, then copy your API key from My Subscriptions. Personal use (included with any Precip app plan): Open the Precip app →\n    Settings → API & AI assistants to copy your personal key.'\n- type: oauth2\n  name: Precip MCP sign-in\n  applies_to: https://api.precip.ai/mcp\n  location: header\n  authorization_servers:\n  - https://ent-api.precip.ai\n  scopes:\n  - mcp:tools\n  evidence: 'WWW-Authenticate: Bearer realm=\"Precip MCP\", resource_metadata=\"https://api.precip.ai/.well-known/oauth-protected-resource/mcp\"; protected-resource document lists authorization_servers https://ent-api.precip.ai\n    and scopes_supported mcp:tools (probed 2026-12-23).'\n  how_to_obtain: The first time you connect, your assistant opens a Precip sign-in page (Google, Apple, Microsoft,\
  \ or email), then choose Allow.\n  docs: https://api-docs.precip.ai/mcp\n- type: x402\n  name: Pay-per-use\n  applies_to: https://api.precip.ai/x402/* and https://api.precip.ai/mcp-x402\n  evidence: No API key or subscription required; 402 Payment Required with the price in the payment-required header, paid in USDC on Base or Monad.\n  docs: https://api-docs.precip.ai/on-demand-x402\ndocs: https://api-docs.precip.ai/subscriptions\n"
source_yaml_url: https://artifacts.apis.io/precip/authentication/precip-authentication.yml
summary_line: 4 schemes
tags:
- Company
- Weather
- Precipitation
- Climate
- Agriculture
- Geospatial
- Soil Moisture
- MCP
- x402
- Webhook
---
