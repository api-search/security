---
anonymous_access: false
api_key_in: []
api_specs:
- filename: importly-io-account-api-openapi.yml
  format: yaml
  label: Importly Account API
  slug: importly-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-account-api-openapi.yml
- filename: importly-io-account-settings-api-openapi.yml
  format: yaml
  label: Importly Account settings API
  slug: importly-io-account-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-account-settings-api-openapi.yml
- filename: importly-io-media-api-openapi.yml
  format: yaml
  label: Importly Media API
  slug: importly-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-media-api-openapi.yml
- filename: importly-io-metadata-api-openapi.yml
  format: yaml
  label: Importly Metadata API
  slug: importly-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-metadata-api-openapi.yml
- filename: importly-io-transcripts-api-openapi.yml
  format: yaml
  label: Importly Transcripts API
  slug: importly-io-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-transcripts-api-openapi.yml
- filename: importly-io-webhooks-api-openapi.yml
  format: yaml
  label: Importly Webhooks API
  slug: importly-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/importly-io/openapi/importly-io-webhooks-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Importly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Importly secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Importly
provider_slug: importly-io
scheme_count: 2
schemes:
- description: 'Your API key from the dashboard, sent as `Authorization: Bearer <api key>`.'
  key_prefix: imp_live_
  keys_per_account: 1
  name: bearerAuth
  rotation: Regenerate on the API key page; the old key stops working immediately.
  scheme: bearer
  sources:
  - openapi/importly-io-openapi.yml
  - https://www.importly.io/docs/authentication
  type: http
- authorization_servers:
  - https://evwkyiywxcdoiigjqudp.supabase.co/auth/v1
  description: MCP clients can sign in to Importly with OAuth instead of sending the API key; the protected resource metadata names a Supabase authorization server.
  name: mcpOAuth
  sources:
  - https://www.importly.io/docs/integrations/mcp
  - https://api.importly.io/.well-known/oauth-protected-resource
  surface: https://mcp.importly.io/mcp
  type: oauth2
slug: importly-io-authentication
source_filename: importly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://www.importly.io/docs/authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Your API key from the dashboard, sent as `Authorization: Bearer <api key>`.'\n  sources:\n  - openapi/importly-io-openapi.yml\n  - https://www.importly.io/docs/authentication\n  key_prefix: imp_live_\n  keys_per_account: 1\n  rotation: Regenerate on the API key page; the old key stops working immediately.\n- name: mcpOAuth\n  type: oauth2\n  surface: https://mcp.importly.io/mcp\n  description: MCP clients can sign in to Importly with OAuth instead of sending the API key; the protected resource metadata names a Supabase authorization server.\n  authorization_servers:\n  - https://evwkyiywxcdoiigjqudp.supabase.co/auth/v1\n  sources:\n  - https://www.importly.io/docs/integrations/mcp\n  - https://api.importly.io/.well-known/oauth-protected-resource\ndocs: https://www.importly.io/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/importly-io/authentication/importly-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Video
- Audio
- Transcription
- Media
- Metadata
- MCP
- Webhook
---
