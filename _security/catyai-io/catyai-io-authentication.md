---
anonymous_access: false
api_key_in: []
api_specs:
- filename: catyai-io-openapi-generated.yml
  format: yaml
  label: CatyAI API
  slug: catyai-io-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/catyai-io/openapi/_ae-authored/catyai-io-openapi-generated.yml
auth_types: []
description: Authentication methods published on CatyAI documentation
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: CatyAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: CatyAI declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: CatyAI
provider_slug: catyai-io
scheme_count: 3
schemes:
- evidence: 'For widget operations, use your API Key : bash curl https://api.catyai.io/api/widget/config -H "X-API-Key: caty_xxxxxxxxxxxxxxxx"'
  header: X-API-Key
  how_to_obtain: Log in to app.catyai.io → Settings → API Keys and copy your widget API key
  key_prefix: caty_
  location: header
  name: Widget API Key
  type: apiKey
- evidence: 'For dashboard operations, use Supabase JWT : bash curl https://api.catyai.io/api/admin/widgets -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."'
  header: Authorization
  how_to_obtain: Sign in via Supabase Auth and get the session token
  location: header
  name: Supabase JWT
  type: http-bearer
- evidence: 'For incoming webhooks, verify the signature: javascript const crypto = require ( ''crypto'' ); function verifyWebhook ( payload , signature , secret ) { ... }'
  header: x-caty-signature
  how_to_obtain: Webhook secret configured with the webhook in the dashboard (Settings → Webhooks); signature is sha256=<HMAC-SHA256 hex> (docs.catyai.io/api/webhooks.html)
  location: header
  name: Webhook Signature
  type: hmac
slug: catyai-io-authentication
source_filename: catyai-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.catyai.io/api/authentication.html
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.catyai.io/api/authentication.html\nsources:\n- https://docs.catyai.io/api/authentication.html\n- https://docs.catyai.io/guide/getting-started.html\n- https://docs.catyai.io/api/webhooks.html\ndescription: Authentication methods published on CatyAI documentation\nschemes:\n- type: apiKey\n  name: Widget API Key\n  evidence: 'For widget operations, use your API Key : bash curl https://api.catyai.io/api/widget/config -H \"X-API-Key:\n    caty_xxxxxxxxxxxxxxxx\"'\n  location: header\n  header: X-API-Key\n  how_to_obtain: Log in to app.catyai.io → Settings → API Keys and copy your widget API key\n  key_prefix: caty_\n- type: http-bearer\n  name: Supabase JWT\n  evidence: 'For dashboard operations, use Supabase JWT : bash curl https://api.catyai.io/api/admin/widgets -H \"Authorization:\n    Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...\"'\n  location: header\n  header: Authorization\n\
  \  how_to_obtain: Sign in via Supabase Auth and get the session token\n- type: hmac\n  name: Webhook Signature\n  evidence: 'For incoming webhooks, verify the signature: javascript const crypto = require ( ''crypto'' ); function\n    verifyWebhook ( payload , signature , secret ) { ... }'\n  location: header\n  header: x-caty-signature\n  how_to_obtain: Webhook secret configured with the webhook in the dashboard (Settings → Webhooks); signature is\n    sha256=<HMAC-SHA256 hex> (docs.catyai.io/api/webhooks.html)\ndocs: https://docs.catyai.io/api/authentication.html\npublic_unauthenticated:\n- GET /geo/v2/lookup\n- GET /api/public/catalog-stats\n- MCP https://api.catyai.io/api/mcp (anonymous initialize and tools/list answered)\n"
source_yaml_url: https://artifacts.apis.io/catyai-io/authentication/catyai-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- E-Commerce
- Product Catalog
- Product Search
- Price Comparison
- Google Shopping
- AI Agents
- MCP
- A2A
- Romania
---
