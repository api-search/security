---
anonymous_access: false
api_key_in:
- query
api_specs:
- filename: fintelligence-ai-criminal-api-openapi.yml
  format: yaml
  label: Fintelligence Criminal API
  slug: fintelligence-ai-criminal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-criminal-api-openapi.yml
- filename: fintelligence-ai-peps-api-openapi.yml
  format: yaml
  label: Fintelligence PEPs API
  slug: fintelligence-ai-peps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-peps-api-openapi.yml
- filename: fintelligence-ai-query-api-openapi.yml
  format: yaml
  label: Fintelligence Query API
  slug: fintelligence-ai-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-query-api-openapi.yml
- filename: fintelligence-ai-sanctions-api-openapi.yml
  format: yaml
  label: Fintelligence Sanctions API
  slug: fintelligence-ai-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fintelligence-ai/openapi/fintelligence-ai-sanctions-api-openapi.yml
auth_types:
- apiKey
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fintelligence Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: Fintelligence secures its APIs with apiKey and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: Fintelligence
provider_slug: fintelligence-ai
scheme_count: 2
schemes:
- description: 'For AI agents acting for a user, who approves the agent once. Authorization code with PKCE (S256); register the client at https://online.fintelligence.ai/api/oauth/register or use the URL of its client metadata document as client_id. Send the access token as `Authorization: Bearer <token>`. Metadata: https://online.fintelligence.ai/.well-known/oauth-authorization-server'
  flows:
  - authorizationUrl: https://online.fintelligence.ai/api/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://online.fintelligence.ai/api/oauth/token
  name: oauth2
  sources:
  - openapi/fintelligence-ai-openapi.yml
  type: oauth2
- description: Your per-user API key. Generate or rotate it on the Profile page.
  in: query
  name: secretKey
  parameter: secret_key
  sources:
  - openapi/fintelligence-ai-openapi.yml
  type: apiKey
slug: fintelligence-ai-authentication
source_filename: fintelligence-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://fintelligence.ai/developers\nsummary:\n  types:\n  - apiKey\n  - oauth2\n  api_key_in:\n  - query\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://online.fintelligence.ai/api/oauth/authorize\n    tokenUrl: https://online.fintelligence.ai/api/oauth/token\n    scopes: 1\n  description: 'For AI agents acting for a user, who approves the agent once. Authorization code with PKCE (S256); register the client at https://online.fintelligence.ai/api/oauth/register or use the URL of its client metadata document as client_id. Send the access token as `Authorization: Bearer <token>`. Metadata: https://online.fintelligence.ai/.well-known/oauth-authorization-server'\n  sources:\n  - openapi/fintelligence-ai-openapi.yml\n- name: secretKey\n  type: apiKey\n  in: query\n  parameter: secret_key\n  description: Your per-user API key.\
  \ Generate or rotate it on the Profile page.\n  sources:\n  - openapi/fintelligence-ai-openapi.yml\ndocs: https://fintelligence.ai/api-docs#authentication\nnotes:\n- 'Search endpoints take the per-user API key as the secret_key query parameter; the Query endpoints take it as the {secret_key} path segment; the MCP server takes it as Authorization: Bearer <key> or in the URL path /api/mcp/<key>/.'\n- A rotated key stops working at once. Each user of an organisation has their own key; accounts are set up for the organisation (book a demo or email info@fintelligence.ai).\n- OAuth 2.0 authorization code with PKCE (S256 only), scope screening. Client registration via RFC 7591 at https://online.fintelligence.ai/api/oauth/register or a client metadata document URL as client_id. Access tokens last one hour; refresh tokens last 60 days and are replaced at every refresh. Revocation (RFC 7009) at https://online.fintelligence.ai/api/oauth/revoke.\n- OAuth tokens work at the MCP server and the sanctions,\
  \ PEP and criminal search endpoints; the adverse media Query endpoints take only the API key in their path.\n- 'Discovery: RFC 8414 metadata at https://online.fintelligence.ai/.well-known/oauth-authorization-server; RFC 9728 protected resource metadata at /.well-known/oauth-protected-resource and /.well-known/oauth-protected-resource/api/mcp/. A request without a valid token gets 401 with WWW-Authenticate pointing to the metadata (observed on the MCP endpoint 2026-12-24).'\nmetadata:\n  authorization_server: https://online.fintelligence.ai/.well-known/oauth-authorization-server\n  protected_resource: https://online.fintelligence.ai/.well-known/oauth-protected-resource\n  pkce:\n  - S256\n  dynamic_client_registration: true\n  client_id_metadata_document_supported: true\ndocs_oauth: https://fintelligence.ai/developers#oauth\n"
source_yaml_url: https://artifacts.apis.io/fintelligence-ai/authentication/fintelligence-ai-authentication.yml
summary_line: apiKey/oauth2 · 2 schemes
tags:
- Company
- AML
- KYC
- Sanctions Screening
- PEP Screening
- Adverse Media
- Compliance
- RegTech
- MCP
---
