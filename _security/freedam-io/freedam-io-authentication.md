---
anonymous_access: false
api_key_in: []
api_specs:
- filename: freedam-io-asset-api-openapi.yml
  format: yaml
  label: Freedam Asset API
  slug: freedam-io-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-asset-api-openapi.yml
- filename: freedam-io-assetembed-api-openapi.yml
  format: yaml
  label: Freedam Asset Embed API
  slug: freedam-io-assetembed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-assetembed-api-openapi.yml
- filename: freedam-io-collection-api-openapi.yml
  format: yaml
  label: Freedam Collection API
  slug: freedam-io-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-collection-api-openapi.yml
- filename: freedam-io-consent-api-openapi.yml
  format: yaml
  label: Freedam Consent API
  slug: freedam-io-consent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-consent-api-openapi.yml
- filename: freedam-io-metadata-api-openapi.yml
  format: yaml
  label: Freedam Metadata API
  slug: freedam-io-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-metadata-api-openapi.yml
- filename: freedam-io-operation-api-openapi.yml
  format: yaml
  label: Freedam Operation API
  slug: freedam-io-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-operation-api-openapi.yml
- filename: freedam-io-publication-api-openapi.yml
  format: yaml
  label: Freedam Publication API
  slug: freedam-io-publication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-publication-api-openapi.yml
- filename: freedam-io-share-api-openapi.yml
  format: yaml
  label: Freedam Share API
  slug: freedam-io-share-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-share-api-openapi.yml
- filename: freedam-io-suggestion-api-openapi.yml
  format: yaml
  label: Freedam Suggestion API
  slug: freedam-io-suggestion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-suggestion-api-openapi.yml
- filename: freedam-io-upload-api-openapi.yml
  format: yaml
  label: Freedam Upload API
  slug: freedam-io-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-upload-api-openapi.yml
- filename: freedam-io-usage-api-openapi.yml
  format: yaml
  label: Freedam Usage API
  slug: freedam-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-usage-api-openapi.yml
- filename: freedam-io-user-api-openapi.yml
  format: yaml
  label: Freedam User API
  slug: freedam-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-user-api-openapi.yml
- filename: freedam-io-webhook-api-openapi.yml
  format: yaml
  label: Freedam Webhook API
  slug: freedam-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-webhook-api-openapi.yml
- filename: freedam-io-api-token-api-openapi.yml
  format: yaml
  label: Freedam API Token API
  slug: freedam-io-api-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freedam-io/openapi/freedam-io-api-token-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Freedam Authentication
name_suffix: Authentication
oauth_flows: []
overview: Freedam secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Freedam
provider_slug: freedam-io
scheme_count: 2
schemes:
- description: 'Application tokens created in Admin -> API Management (or POST /v1/tokens with admin:full), sent as Authorization: Bearer. Tokens carry abilities; the full token is shown only once; revocation is instant; optional expiry.'
  name: http
  scheme: bearer
  scopes_ref: scopes/freedam-io-scopes.yml
  sources:
  - openapi/freedam-io-openapi.yml
  type: http
- authorization_servers:
  - https://freedam.io/mcp
  description: MCP clients sign in with OAuth; Freedam finds the workspace and the user approves access. Protected-resource metadata served at /.well-known/oauth-protected-resource/mcp.
  name: mcp-oauth
  scopes:
  - mcp
  sources:
  - https://freedam.io/developers/mcp
  - https://freedam.io/.well-known/oauth-protected-resource/mcp
  surface: MCP server https://freedam.io/mcp
  type: oauth2
slug: freedam-io-authentication
source_filename: freedam-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://freedam.io/docs/api-authentication\n- openapi/freedam-io-openapi.yml\n- https://freedam.io/.well-known/oauth-protected-resource/mcp\ndocs: https://freedam.io/docs/api-authentication\nsummary:\n  types:\n  - http\n  - oauth2\nschemes:\n- name: http\n  type: http\n  scheme: bearer\n  sources:\n  - openapi/freedam-io-openapi.yml\n  description: 'Application tokens created in Admin -> API Management (or POST /v1/tokens with admin:full), sent as Authorization: Bearer. Tokens carry abilities; the full token is shown only once; revocation\n    is instant; optional expiry.'\n  scopes_ref: scopes/freedam-io-scopes.yml\n- name: mcp-oauth\n  type: oauth2\n  surface: MCP server https://freedam.io/mcp\n  description: MCP clients sign in with OAuth; Freedam finds the workspace and the user approves access. Protected-resource metadata served at /.well-known/oauth-protected-resource/mcp.\n  authorization_servers:\n  - https://freedam.io/mcp\n\
  \  scopes:\n  - mcp\n  sources:\n  - https://freedam.io/developers/mcp\n  - https://freedam.io/.well-known/oauth-protected-resource/mcp\n"
source_yaml_url: https://artifacts.apis.io/freedam-io/authentication/freedam-io-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Digital Asset Management
- Brand Management
- Media Management
- MCP
- Webhook
- Content Credentials
---
