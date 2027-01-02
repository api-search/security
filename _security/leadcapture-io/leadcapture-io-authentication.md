---
anonymous_access: false
api_key_in: []
api_specs:
- filename: leadcapture-io-openapi-generated.yml
  format: yaml
  label: LeadCapture Data API
  slug: leadcapture-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leadcapture-io/openapi/_ae-authored/leadcapture-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LeadCapture Authentication
name_suffix: Authentication
oauth_flows: []
overview: LeadCapture declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: LeadCapture
provider_slug: leadcapture-io
scheme_count: 2
schemes:
- applies_to:
  - LeadCapture Data API
  - LeadCapture MCP Server
  description: API keys are created under Settings -> Developer / Settings -> API Keys, shown once, and revocable. A Data API key (leads:read) does not work for MCP; MCP keys need the mcp scope.
  format: Bearer lc_live_...
  header: Authorization
  in: header
  key_prefix: lc_live_
  name: apiKeyBearer
  scheme: bearer
  type: http
- applies_to:
  - LeadCapture MCP Server
  description: OAuth 2.1 with PKCE and dynamic client registration for MCP clients such as Claude custom connectors; consent grants all Agent Access scopes in one step.
  flows:
    authorizationCode:
      authorizationUrl: https://my.leadcapture.io/api/oauth/authorize
      dynamic_client_registration: https://my.leadcapture.io/api/oauth/register
      pkce: S256
      refresh: true
      tokenUrl: https://my.leadcapture.io/api/oauth/token
  name: oauth2
  type: oauth2
slug: leadcapture-io-authentication
source_filename: leadcapture-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.leadcapture.io/article/353-data-api\n- https://docs.leadcapture.io/article/366-how-agent-access-works-setting-up-mcp-with-claude\n- https://my.leadcapture.io/.well-known/oauth-authorization-server\ndocs: https://docs.leadcapture.io/article/353-data-api\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: Bearer lc_live_...\n  key_prefix: lc_live_\n  applies_to:\n  - LeadCapture Data API\n  - LeadCapture MCP Server\n  description: API keys are created under Settings -> Developer / Settings -> API Keys, shown once, and revocable. A Data API key (leads:read) does not work for MCP; MCP keys need the mcp scope.\n- name: oauth2\n  type: oauth2\n  flows:\n    authorizationCode:\n      authorizationUrl: https://my.leadcapture.io/api/oauth/authorize\n      tokenUrl: https://my.leadcapture.io/api/oauth/token\n      pkce: S256\n      dynamic_client_registration:\
  \ https://my.leadcapture.io/api/oauth/register\n      refresh: true\n  applies_to:\n  - LeadCapture MCP Server\n  description: OAuth 2.1 with PKCE and dynamic client registration for MCP clients such as Claude custom connectors; consent grants all Agent Access scopes in one step.\n"
source_yaml_url: https://artifacts.apis.io/leadcapture-io/authentication/leadcapture-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Lead Generation
- Lead Capture
- Forms
- Funnels
- Landing Pages
- Marketing
- MCP
- Webhook
- Data API
---
