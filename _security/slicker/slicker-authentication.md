---
anonymous_access: false
api_key_in: []
api_specs:
- filename: slicker-ingestservice-api-openapi.yml
  format: yaml
  label: Slicker Ingest Service API
  slug: slicker-ingestservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-ingestservice-api-openapi.yml
- filename: slicker-pause-collection-api-openapi.yml
  format: yaml
  label: Slicker Pause Collection API
  slug: slicker-pause-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-pause-collection-api-openapi.yml
- filename: slicker-publicapiservice-api-openapi.yml
  format: yaml
  label: Slicker Public API Service API
  slug: slicker-publicapiservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-publicapiservice-api-openapi.yml
- filename: slicker-recovery-action-api-openapi.yml
  format: yaml
  label: Slicker Recovery Action API
  slug: slicker-recovery-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-recovery-action-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Slicker Authentication
name_suffix: Authentication
oauth_flows: []
overview: Slicker declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Slicker
provider_slug: slicker
scheme_count: 3
schemes:
- applies_to:
  - Slicker Public API
  - Slicker Ingest API
  bearerFormat: API key
  description: The API uses Bearer token authentication. An API key from Slicker which should be included in all API requests via the Authorization header.
  header: Authorization
  in: header
  key_management: https://auth.slickerhq.com/org/api_keys
  name: bearerAuth
  note: Organization API keys are described in the MCP docs as "a full administrator credential" (no per-key scoping).
  scheme: bearer
  source: https://docs.slickerhq.com/api-reference/overview
  type: http
- applies_to:
  - Slicker MCP server https://api.slickerhq.com/mcp
  description: Recommended MCP authentication is "Sign in to Slicker with OAuth"; the connection requests slicker:read and optionally slicker:alerts:write. Organization API keys are accepted as an alternative Bearer token.
  name: slickerOAuth (MCP)
  scopes:
  - slicker:read
  - slicker:alerts:write
  source: https://docs.slickerhq.com/mcp/connect
  type: oauth2
- applies_to:
  - Slicker Merchant Webhook API
  description: Slicker authenticates to the merchant's own webhook endpoint with a Bearer token (Authorization Bearer YOUR_WEBHOOK_TOKEN) or HTTP Basic, per the webhook contract; IP ranges available on request for allow-listing.
  name: merchant webhook endpoint auth (outbound)
  scheme: bearer | basic
  source: https://docs.slickerhq.com/integrations/billing/custom/api/webhook
  type: http
slug: slicker-authentication
source_filename: slicker-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.slickerhq.com/api-reference/overview\ndocs: https://docs.slickerhq.com/api-reference/overview\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: API key\n  in: header\n  header: Authorization\n  applies_to: [Slicker Public API, Slicker Ingest API]\n  description: \"The API uses Bearer token authentication. An API key from Slicker which should be included in all API requests via the Authorization header.\"\n  key_management: https://auth.slickerhq.com/org/api_keys\n  note: Organization API keys are described in the MCP docs as \"a full administrator credential\" (no per-key scoping).\n  source: https://docs.slickerhq.com/api-reference/overview\n- name: slickerOAuth (MCP)\n  type: oauth2\n  applies_to: [Slicker MCP server https://api.slickerhq.com/mcp]\n  description: Recommended MCP authentication is \"Sign in to Slicker with OAuth\"; the connection requests slicker:read and optionally\
  \ slicker:alerts:write. Organization API keys are accepted as an alternative Bearer token.\n  scopes: [slicker:read, slicker:alerts:write]\n  source: https://docs.slickerhq.com/mcp/connect\n- name: merchant webhook endpoint auth (outbound)\n  type: http\n  scheme: bearer | basic\n  applies_to: [Slicker Merchant Webhook API]\n  description: Slicker authenticates to the merchant's own webhook endpoint with a Bearer token (Authorization Bearer YOUR_WEBHOOK_TOKEN) or HTTP Basic, per the webhook contract; IP ranges available on request for allow-listing.\n  source: https://docs.slickerhq.com/integrations/billing/custom/api/webhook\n"
source_yaml_url: https://artifacts.apis.io/slicker/authentication/slicker-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Payments
- Failed Payment Recovery
- Dunning
- Payment Analytics
- Subscriptions
- Billing
- Artificial Intelligence
- MCP
---
