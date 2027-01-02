---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Pensero Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pensero declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Pensero
provider_slug: pensero-ai
scheme_count: 2
schemes:
- api: Pensero MCP
  flows:
    authorizationCode:
      authorizationUrl: https://pensero.ai/api/v1/mcp/oauth/authorize
      tokenUrl: https://pensero.ai/api/v1/mcp/oauth/token
  grant_types:
  - authorization_code
  - refresh_token
  name: Pensero MCP OAuth
  pkce:
  - S256
  - plain
  registration_endpoint: https://pensero.ai/api/v1/mcp/oauth/register
  source: https://pensero.ai/.well-known/oauth-authorization-server
  token_endpoint_auth_methods:
  - none
  type: oauth2
- api: Pensero OpenTelemetry Ingest; Pensero Custom Agents
  env_vars:
  - PENSERO_OTEL_TOKEN
  format: token_id:secret (one value with the colon, not Base64-encoded)
  header: 'Authorization: Bearer $PENSERO_OTEL_TOKEN'
  issued_by: Organization admin, Integrations -> Custom agents / Developer telemetry setup
  name: Organization token (bearer)
  scheme: bearer
  source: https://help.pensero.ai/en/articles/19152993-connect-custom-agents-to-pensero
  type: http
slug: pensero-ai-authentication
source_filename: pensero-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://help.pensero.ai/en/articles/19149573-build-your-own-opentelemetry-producer-for-pensero\ndocs: https://help.pensero.ai/en/articles/19152993-connect-custom-agents-to-pensero\nschemes:\n- name: Pensero MCP OAuth\n  type: oauth2\n  api: Pensero MCP\n  flows:\n    authorizationCode:\n      authorizationUrl: https://pensero.ai/api/v1/mcp/oauth/authorize\n      tokenUrl: https://pensero.ai/api/v1/mcp/oauth/token\n  pkce:\n  - S256\n  - plain\n  registration_endpoint: https://pensero.ai/api/v1/mcp/oauth/register\n  token_endpoint_auth_methods:\n  - none\n  grant_types:\n  - authorization_code\n  - refresh_token\n  source: https://pensero.ai/.well-known/oauth-authorization-server\n- name: Organization token (bearer)\n  type: http\n  scheme: bearer\n  api: Pensero OpenTelemetry Ingest; Pensero Custom Agents\n  format: token_id:secret (one value with the colon, not Base64-encoded)\n  header: 'Authorization: Bearer $PENSERO_OTEL_TOKEN'\n\
  \  issued_by: Organization admin, Integrations -> Custom agents / Developer telemetry setup\n  env_vars:\n  - PENSERO_OTEL_TOKEN\n  source: https://help.pensero.ai/en/articles/19152993-connect-custom-agents-to-pensero\nsummary: MCP uses OAuth 2.0 authorization code with PKCE and dynamic client registration; telemetry and custom-agent ingest use a bearer organization token shared with OpenTelemetry.\n"
source_yaml_url: https://artifacts.apis.io/pensero-ai/authentication/pensero-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Engineering Intelligence
- Developer Productivity
- AI Coding Agents
- MCP
- OpenTelemetry
- Analytics
- R&D Capitalization
---
