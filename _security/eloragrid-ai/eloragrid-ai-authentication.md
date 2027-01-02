---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eloragrid-ai-mcp-api-openapi.yml
  format: yaml
  label: Elora MCP
  slug: elora-mcp
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-mcp-api-openapi.yml
- filename: eloragrid-ai-agent-keys-api-openapi.yml
  format: yaml
  label: Elora Grid Agent Keys API
  slug: eloragrid-ai-agent-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-agent-keys-api-openapi.yml
- filename: eloragrid-ai-allowance-api-openapi.yml
  format: yaml
  label: Elora Grid Allowance API
  slug: eloragrid-ai-allowance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-allowance-api-openapi.yml
- filename: eloragrid-ai-artifacts-api-openapi.yml
  format: yaml
  label: Elora Grid Artifacts API
  slug: eloragrid-ai-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-artifacts-api-openapi.yml
- filename: eloragrid-ai-cables-api-openapi.yml
  format: yaml
  label: Elora Grid Cables API
  slug: eloragrid-ai-cables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-cables-api-openapi.yml
- filename: eloragrid-ai-capabilities-api-openapi.yml
  format: yaml
  label: Elora Grid Capabilities API
  slug: eloragrid-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-capabilities-api-openapi.yml
- filename: eloragrid-ai-deliveries-api-openapi.yml
  format: yaml
  label: Elora Grid Deliveries API
  slug: eloragrid-ai-deliveries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-deliveries-api-openapi.yml
- filename: eloragrid-ai-documents-api-openapi.yml
  format: yaml
  label: Elora Grid Documents API
  slug: eloragrid-ai-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-documents-api-openapi.yml
- filename: eloragrid-ai-items-api-openapi.yml
  format: yaml
  label: Elora Grid Items API
  slug: eloragrid-ai-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-items-api-openapi.yml
- filename: eloragrid-ai-tools-api-openapi.yml
  format: yaml
  label: Elora Grid Tools API
  slug: eloragrid-ai-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eloragrid-ai/openapi/eloragrid-ai-tools-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Elora Grid Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Elora Grid secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Elora Grid
provider_slug: eloragrid-ai
scheme_count: 2
schemes:
- description: Scoped download credential, required to download any file. Get one in one request with POST /agent-keys, or create a revocable agent token from Connect an API client after browser registration. Search and metadata need none. Tokens expire with the registration (up to 30 days); use Authorization only. Legacy registration bearer credentials remain accepted. After the verified owner approves an agent
  name: RegistrationBearer
  scheme: bearer
  sources:
  - openapi/eloragrid-ai-equipment-library-api-openapi.yml
  type: http
- description: Elora OAuth with PKCE and resource binding for private tools. Public catalogue calls need no login. Consent groups optional creation/editing and downloads; declined scopes are absent from tokens and cannot be added by refresh. Discover the issuer metadata and request new consent for additional scopes.
  flows:
  - authorizationUrl: https://app.eloragrid.ai/api/mcp/oauth/authorize/
    flow: authorizationCode
    scopes: 6
    tokenUrl: https://app.eloragrid.ai/api/mcp/oauth/token/
  name: EloraOAuth
  sources:
  - openapi/eloragrid-ai-mcp-api-openapi.yml
  type: oauth2
slug: eloragrid-ai-authentication
source_filename: eloragrid-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://mcp.eloragrid.ai/docs/agents.md\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: RegistrationBearer\n  type: http\n  scheme: bearer\n  description: Scoped download credential, required to download any file. Get one in one request with POST /agent-keys, or create a revocable agent token from Connect an API client after browser registration. Search and metadata need none. Tokens expire with the registration (up to 30 days); use Authorization only. Legacy registration bearer credentials remain accepted. After the verified owner approves an agent\n  sources:\n  - openapi/eloragrid-ai-equipment-library-api-openapi.yml\n- name: EloraOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://app.eloragrid.ai/api/mcp/oauth/authorize/\n    tokenUrl: https://app.eloragrid.ai/api/mcp/oauth/token/\n    scopes: 6\n  description: Elora OAuth with\
  \ PKCE and resource binding for private tools. Public catalogue calls need no login. Consent groups optional creation/editing and downloads; declined scopes are absent from tokens and cannot be added by refresh. Discover the issuer metadata and request new consent for additional scopes.\n  sources:\n  - openapi/eloragrid-ai-mcp-api-openapi.yml\ndocs: https://mcp.eloragrid.ai/docs/agents.md\nanonymous_access: Search and metadata on the Equipment Library API, the CAD discovery endpoints, the Power cable data API and the public MCP equipment tools need no credential.\nagent_key:\n  obtain: POST https://eloragrid.ai/api/cad/v1/agent-keys (or MCP create_agent_key) with the email of the person or team using the agent\n  header: 'Authorization: Bearer <credential>'\n  lifetime: A key lasts 30 days; an email can hold five active keys.\noauth2_metadata:\n  protected_resource: https://mcp.eloragrid.ai/.well-known/oauth-protected-resource\n  authorization_server: https://app.eloragrid.ai/.well-known/oauth-authorization-server\n\
  \  pkce: S256\n  token_endpoint_auth_methods:\n  - none\n  dynamic_registration: https://app.eloragrid.ai/api/mcp/oauth/register/\n  client_id_metadata_document_supported: true\n  revocation_endpoint: https://app.eloragrid.ai/api/mcp/oauth/revoke/\ndocs_additional:\n- https://eloragrid.ai/tools/cad-library/agents.md\n"
source_yaml_url: https://artifacts.apis.io/eloragrid-ai/authentication/eloragrid-ai-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Electrical Engineering
- CAD
- Engineering Drawings
- Energy
- AI Drafting
- Equipment Data
- MCP
- Agent-Native
---
