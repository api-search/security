---
anonymous_access: false
api_key_in: []
api_specs:
- filename: medux-io-ai-avatar-api-openapi.yml
  format: yaml
  label: Medux AI Avatar API
  slug: medux-io-ai-avatar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-ai-avatar-api-openapi.yml
- filename: medux-io-developer-tools-api-openapi.yml
  format: yaml
  label: Medux Developer Tools API
  slug: medux-io-developer-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-developer-tools-api-openapi.yml
- filename: medux-io-documents-pdf-api-openapi.yml
  format: yaml
  label: Medux Documents & PDF API
  slug: medux-io-documents-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-documents-pdf-api-openapi.yml
- filename: medux-io-image-api-openapi.yml
  format: yaml
  label: Medux Image API
  slug: medux-io-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-image-api-openapi.yml
- filename: medux-io-video-api-openapi.yml
  format: yaml
  label: Medux Video API
  slug: medux-io-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-video-api-openapi.yml
- filename: medux-io-voice-audio-api-openapi.yml
  format: yaml
  label: Medux Voice & Audio API
  slug: medux-io-voice-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medux-io/openapi/medux-io-voice-audio-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Medux Authentication
name_suffix: Authentication
oauth_flows: []
overview: Medux declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Medux
provider_slug: medux-io
scheme_count: 2
schemes:
- applies_to: REST API (https://api.medux.io) and MCP
  env_var: MEDUX_API_KEY
  header: 'Authorization: Bearer <MEDUX_API_KEY>'
  key_format: sk-medux-...
  management: Create, rotate, and manage keys in Account / API Keys; the Free plan allows 1 active API key.
  name: bearerAuth
  scheme: bearer
  type: http
- applies_to: MCP server only (https://medux.io/mcp)
  dynamic_client_registration: https://medux.io/oauth/register
  flows:
    authorizationCode:
      authorizationUrl: https://medux.io/oauth/authorize
      pkce: S256
      scopes:
      - mcp:tools
      tokenUrl: https://medux.io/oauth/token
  name: mcpOAuth
  protected_resource_metadata: https://medux.io/.well-known/oauth-protected-resource
  revocation: https://medux.io/oauth/revoke
  type: oauth2
slug: medux-io-authentication
source_filename: medux-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://github.com/MeduxIO/medux-api-examples/blob/main/docs/authentication.md\ndocs: https://medux.io/overview/api\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  applies_to: REST API (https://api.medux.io) and MCP\n  key_format: sk-medux-...\n  header: 'Authorization: Bearer <MEDUX_API_KEY>'\n  env_var: MEDUX_API_KEY\n  management: Create, rotate, and manage keys in Account / API Keys; the Free plan allows 1 active API key.\n- name: mcpOAuth\n  type: oauth2\n  applies_to: MCP server only (https://medux.io/mcp)\n  flows:\n    authorizationCode:\n      authorizationUrl: https://medux.io/oauth/authorize\n      tokenUrl: https://medux.io/oauth/token\n      pkce: S256\n      scopes:\n      - mcp:tools\n  dynamic_client_registration: https://medux.io/oauth/register\n  revocation: https://medux.io/oauth/revoke\n  protected_resource_metadata: https://medux.io/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/medux-io/authentication/medux-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Video
- Image Generation
- Text-to-Speech
- Voice Cloning
- Avatars
- Media Processing
- Document Conversion
- MCP
- Generative AI
---
