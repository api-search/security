---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: carimage-dev-3d-models-api-openapi.yml
  format: yaml
  label: Car Image API 3D models API
  slug: carimage-dev-3d-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-3d-models-api-openapi.yml
- filename: carimage-dev-account-api-openapi.yml
  format: yaml
  label: Car Image API Account API
  slug: carimage-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-account-api-openapi.yml
- filename: carimage-dev-agents-api-openapi.yml
  format: yaml
  label: Car Image API Agents API
  slug: carimage-dev-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-agents-api-openapi.yml
- filename: carimage-dev-auth-api-openapi.yml
  format: yaml
  label: Car Image API Auth API
  slug: carimage-dev-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-auth-api-openapi.yml
- filename: carimage-dev-billing-api-openapi.yml
  format: yaml
  label: Car Image API Billing API
  slug: carimage-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-billing-api-openapi.yml
- filename: carimage-dev-catalog-api-openapi.yml
  format: yaml
  label: Car Image API Catalog API
  slug: carimage-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-catalog-api-openapi.yml
- filename: carimage-dev-feedback-api-openapi.yml
  format: yaml
  label: Car Image API Feedback API
  slug: carimage-dev-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-feedback-api-openapi.yml
- filename: carimage-dev-image-packs-api-openapi.yml
  format: yaml
  label: Car Image API Image Packs API
  slug: carimage-dev-image-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-image-packs-api-openapi.yml
- filename: carimage-dev-images-api-openapi.yml
  format: yaml
  label: Car Image API Images API
  slug: carimage-dev-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-images-api-openapi.yml
- filename: carimage-dev-legacy-api-openapi.yml
  format: yaml
  label: Car Image API Legacy API
  slug: carimage-dev-legacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-legacy-api-openapi.yml
- filename: carimage-dev-quality-api-openapi.yml
  format: yaml
  label: Car Image API Quality API
  slug: carimage-dev-quality-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-quality-api-openapi.yml
- filename: carimage-dev-reviews-api-openapi.yml
  format: yaml
  label: Car Image API Reviews API
  slug: carimage-dev-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-reviews-api-openapi.yml
- filename: carimage-dev-signed-urls-api-openapi.yml
  format: yaml
  label: Car Image API Signed URLs API
  slug: carimage-dev-signed-urls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-signed-urls-api-openapi.yml
- filename: carimage-dev-vin-api-openapi.yml
  format: yaml
  label: Car Image API VIN API
  slug: carimage-dev-vin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-vin-api-openapi.yml
- filename: carimage-dev-webhooks-api-openapi.yml
  format: yaml
  label: Car Image API Webhooks API
  slug: carimage-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carimage-dev/openapi/carimage-dev-webhooks-api-openapi.yml
auth_types:
- http
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Car Image API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Car Image API secures its APIs with http, apiKey, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Car Image API
provider_slug: carimage-dev
scheme_count: 3
schemes:
- bearerFormat: cimg_ API key
  description: 'Authorization: Bearer cimg_... (preferred). Keys are 37 characters starting with cimg_. Create at /dashboard or with `npx @meterapp/car-image login`.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/carimage-dev-openapi.yml
  - https://carimage.dev/llms-full.txt
  type: http
- description: 'Compatibility header; `Authorization: Bearer` is preferred.'
  in: header
  name: apiKeyHeader
  parameter: x-api-key
  sources:
  - openapi/carimage-dev-openapi.yml
  type: apiKey
- applies_to: remote MCP server https://carimage.dev/api/mcp
  description: OAuth 2.1 for MCP clients; discovery via https://carimage.dev/.well-known/oauth-protected-resource; Supabase Auth is the authorization server, with dynamic client registration (RFC 7591) and authorization code with PKCE; human approves at https://carimage.dev/oauth/consent. A connected app is granted images:read and account:read.
  name: mcpOAuth
  note: Documented only; not declared in the OpenAPI securitySchemes and not exercised by this pipeline.
  sources:
  - https://carimage.dev/llms-full.txt
  type: oauth2
slug: carimage-dev-authentication
source_filename: carimage-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://carimage.dev/llms-full.txt\ndocs: https://carimage.dev/docs/authentication\nsummary:\n  types: [http, apiKey, oauth2]\n  api_key_in: [header]\n  key_prefix: cimg_\n  key_length: 37\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: cimg_ API key\n  description: 'Authorization: Bearer cimg_... (preferred). Keys are 37 characters starting with cimg_. Create at /dashboard or with `npx @meterapp/car-image login`.'\n  sources: [openapi/carimage-dev-openapi.yml, https://carimage.dev/llms-full.txt]\n- name: apiKeyHeader\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'Compatibility header; `Authorization: Bearer` is preferred.'\n  sources: [openapi/carimage-dev-openapi.yml]\n- name: mcpOAuth\n  type: oauth2\n  applies_to: remote MCP server https://carimage.dev/api/mcp\n  description: OAuth 2.1 for MCP clients; discovery via https://carimage.dev/.well-known/oauth-protected-resource;\
  \ Supabase Auth is the authorization server, with dynamic client registration (RFC 7591) and authorization code with PKCE; human approves at https://carimage.dev/oauth/consent. A connected app is granted images:read and account:read.\n  sources: [https://carimage.dev/llms-full.txt]\n  note: Documented only; not declared in the OpenAPI securitySchemes and not exercised by this pipeline.\nkey_acquisition:\n- 'Device flow: `npx @meterapp/car-image login` (POST /api/auth/device/code then poll POST /api/auth/device/token; expires_in 600, interval 3). Documented, not called.'\n- Dashboard https://carimage.dev/dashboard — create and revoke keys.\nguidance: Never place a key in a URL, prompt, tool output, MCP config file committed to a repo, or log. Browsers must never see a key; give them signed delivery URLs instead.\nscopes: scopes/carimage-dev-scopes.yml\n"
source_yaml_url: https://artifacts.apis.io/carimage-dev/authentication/carimage-dev-authentication.yml
summary_line: http/apiKey/oauth2 · 3 schemes
tags:
- Company
- Automotive
- Vehicle Images
- Images
- Car Data
- VIN Decoding
- Dealers
- Marketplaces
- MCP
---
