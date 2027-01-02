---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: OnMusic AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: OnMusic AI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: OnMusic AI
provider_slug: onmusic-ai
scheme_count: 2
schemes:
- applies_to: https://mcp.onmusic.ai/mcp
  authorization_endpoint: https://mcp.onmusic.ai/authorize
  bearer_methods:
  - header
  client_id_metadata_document_supported: true
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  name: OnMusic OAuth (MCP studio)
  note: 'Docs: "Sign-in is OAuth, so there is no API key to copy." Connected assistants are listed and revoked at onmusic.ai/app/connect. Endpoints read from the anonymous discovery documents; none were called.'
  pkce: S256
  protected_resource_metadata: https://mcp.onmusic.ai/.well-known/oauth-protected-resource/mcp
  registration_endpoint: https://mcp.onmusic.ai/register
  revocation_endpoint: https://mcp.onmusic.ai/revoke
  scopes:
  - music:read
  - music:create
  - account:read
  token_endpoint: https://mcp.onmusic.ai/token
  token_endpoint_auth_methods:
  - none
  - client_secret_post
  - client_secret_basic
  type: oauth2
- applies_to: https://mcp.onmusic.ai/songwriter
  name: none (Songwriter)
  note: '"Server URL (Streamable HTTP, no authentication)" per https://onmusic.ai/songwriter; confirmed by a 200 to initialize.'
  type: none
slug: onmusic-ai-authentication
source_filename: onmusic-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: https://mcp.onmusic.ai/.well-known/oauth-authorization-server\ndocs: https://onmusic.ai/mcp\nschemes:\n- name: OnMusic OAuth (MCP studio)\n  type: oauth2\n  applies_to: https://mcp.onmusic.ai/mcp\n  flows:\n  - authorization_code\n  grant_types:\n  - authorization_code\n  - refresh_token\n  pkce: S256\n  authorization_endpoint: https://mcp.onmusic.ai/authorize\n  token_endpoint: https://mcp.onmusic.ai/token\n  registration_endpoint: https://mcp.onmusic.ai/register\n  revocation_endpoint: https://mcp.onmusic.ai/revoke\n  token_endpoint_auth_methods:\n  - none\n  - client_secret_post\n  - client_secret_basic\n  bearer_methods:\n  - header\n  scopes:\n  - music:read\n  - music:create\n  - account:read\n  protected_resource_metadata: https://mcp.onmusic.ai/.well-known/oauth-protected-resource/mcp\n  client_id_metadata_document_supported: true\n  note: 'Docs: \"Sign-in is OAuth, so there is no API key to copy.\" Connected assistants\
  \ are listed and revoked at onmusic.ai/app/connect. Endpoints read from the anonymous discovery documents; none were called.'\n- name: none (Songwriter)\n  type: none\n  applies_to: https://mcp.onmusic.ai/songwriter\n  note: '\"Server URL (Streamable HTTP, no authentication)\" per https://onmusic.ai/songwriter; confirmed by a 200 to initialize.'\napi_keys: none — the provider documents no API keys (\"No API key\")\n"
source_yaml_url: https://artifacts.apis.io/onmusic-ai/authentication/onmusic-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Music
- Generative AI
- Audio
- MCP
- Songwriting
---
