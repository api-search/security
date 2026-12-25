---
anonymous_access: false
api_key_in: []
api_specs:
- filename: docnexus-ai-provider-profile-v2-api-openapi.yml
  format: yaml
  label: DocNexus Provider Profile v2 API
  slug: docnexus-ai-provider-profile-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-profile-v2-api-openapi.yml
- filename: docnexus-ai-provider-profile-v3-api-openapi.yml
  format: yaml
  label: DocNexus Provider Profile v3 API
  slug: docnexus-ai-provider-profile-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-profile-v3-api-openapi.yml
- filename: docnexus-ai-provider-search-v2-api-openapi.yml
  format: yaml
  label: DocNexus Provider Search v2 API
  slug: docnexus-ai-provider-search-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-search-v2-api-openapi.yml
- filename: docnexus-ai-provider-search-v3-api-openapi.yml
  format: yaml
  label: DocNexus Provider Search v3 API
  slug: docnexus-ai-provider-search-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/docnexus-ai/openapi/docnexus-ai-provider-search-v3-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: DocNexus Authentication
name_suffix: Authentication
oauth_flows: []
overview: DocNexus declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: DocNexus
provider_slug: docnexus-ai
scheme_count: 3
schemes:
- applies_to: DocNexus API v3 (/v3/*)
  in: header
  name: api-key
  note: Declared as an optional operation header parameter (not a securityScheme) on every /v3 operation; issuance undocumented.
  parameter: api-key
  source: https://api.docnexus.ai/openapi.json
  type: apiKey
- applies_to: DocNexus Advanced Search MCP (https://mcp.docnexus.ai/mcp)
  authorization_servers:
  - https://mcp.docnexus.ai
  bearer_methods:
  - header
  dynamic_client_registration: true
  evidence: '"Sign-in uses OAuth 2.0 with PKCE; your client opens a browser window the first time you connect." / "The server supports dynamic client registration, so no client ID is needed." / "Claude authenticates through Cognito; the user''s token is forwarded to Advanced Search unchanged."'
  flow: authorizationCode
  identity_provider: AWS Cognito
  name: mcp-oauth
  pkce: true
  protected_resource_metadata: https://mcp.docnexus.ai/.well-known/oauth-protected-resource
  type: oauth2
- applies_to: DocNexus NexusIQ MCP (https://mcp.docnexus.ai/nexusiq/mcp)
  dynamic_client_registration: true
  evidence: '"Sign-in uses OAuth 2.1 with PKCE: the first time you connect, your client opens the NexusIQ sign-in page at `superagent.docnexus.ai`, where you sign in and approve access."'
  flow: authorizationCode
  name: nexusiq-oauth
  pkce: true
  source: https://github.com/docnexusai/docnexus-nexusiq-mcp-server
  type: oauth2
slug: docnexus-ai-authentication
source_filename: docnexus-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.docnexus.ai/tools\ndocs: https://mcp.docnexus.ai/tools\nsee_also:\n- https://github.com/docnexusai/docnexus-mcp-server\n- https://github.com/docnexusai/docnexus-nexusiq-mcp-server\nnote: The REST OpenAPI (api.docnexus.ai/openapi.json, v0.0.1 beta) declares no securitySchemes; the v3 operations instead take an optional `api-key` request header parameter, and the v2 operations take none. No public page documents how API keys are issued; the terms say API access \"is governed by the access and permissions granted in your SOW and MSA\". The MCP connectors use OAuth with PKCE against the user's DocNexus account.\nschemes:\n- name: api-key\n  type: apiKey\n  in: header\n  parameter: api-key\n  applies_to: DocNexus API v3 (/v3/*)\n  source: https://api.docnexus.ai/openapi.json\n  note: Declared as an optional operation header parameter (not a securityScheme) on every /v3 operation; issuance undocumented.\n- name: mcp-oauth\n\
  \  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  applies_to: DocNexus Advanced Search MCP (https://mcp.docnexus.ai/mcp)\n  authorization_servers:\n  - https://mcp.docnexus.ai\n  protected_resource_metadata: https://mcp.docnexus.ai/.well-known/oauth-protected-resource\n  bearer_methods: [header]\n  identity_provider: AWS Cognito\n  evidence: '\"Sign-in uses OAuth 2.0 with PKCE; your client opens a browser window the first time you connect.\" / \"The server supports dynamic client registration, so no client ID is needed.\" / \"Claude authenticates through Cognito; the user''s token is forwarded to Advanced Search unchanged.\"'\n- name: nexusiq-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: true\n  dynamic_client_registration: true\n  applies_to: DocNexus NexusIQ MCP (https://mcp.docnexus.ai/nexusiq/mcp)\n  evidence: '\"Sign-in uses OAuth 2.1 with PKCE: the first time you connect, your client opens the NexusIQ sign-in page at `superagent.docnexus.ai`,\
  \ where you sign in and approve access.\"'\n  source: https://github.com/docnexusai/docnexus-nexusiq-mcp-server\n"
source_yaml_url: https://artifacts.apis.io/docnexus-ai/authentication/docnexus-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Healthcare
- Life Sciences
- Real-World Data
- Artificial Intelligence
- Healthcare Providers
- Claims Data
- MCP
---
