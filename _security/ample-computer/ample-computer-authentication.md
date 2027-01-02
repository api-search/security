---
anonymous_access: false
api_key_in: []
api_specs:
- filename: ample-computer-a2a-api-openapi.yml
  format: yaml
  label: Ample Computer A2a API
  slug: ample-computer-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-a2a-api-openapi.yml
- filename: ample-computer-account-api-openapi.yml
  format: yaml
  label: Ample Computer Account API
  slug: ample-computer-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-account-api-openapi.yml
- filename: ample-computer-auth-api-openapi.yml
  format: yaml
  label: Ample Computer Auth API
  slug: ample-computer-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-auth-api-openapi.yml
- filename: ample-computer-buckets-api-openapi.yml
  format: yaml
  label: Ample Computer Buckets API
  slug: ample-computer-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-buckets-api-openapi.yml
- filename: ample-computer-catalog-api-openapi.yml
  format: yaml
  label: Ample Computer Catalog API
  slug: ample-computer-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-catalog-api-openapi.yml
- filename: ample-computer-databases-api-openapi.yml
  format: yaml
  label: Ample Computer Databases API
  slug: ample-computer-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-databases-api-openapi.yml
- filename: ample-computer-deployments-api-openapi.yml
  format: yaml
  label: Ample Computer Deployments API
  slug: ample-computer-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-deployments-api-openapi.yml
- filename: ample-computer-domains-api-openapi.yml
  format: yaml
  label: Ample Computer Domains API
  slug: ample-computer-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-domains-api-openapi.yml
- filename: ample-computer-email-api-openapi.yml
  format: yaml
  label: Ample Computer Email API
  slug: ample-computer-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-email-api-openapi.yml
- filename: ample-computer-jobs-api-openapi.yml
  format: yaml
  label: Ample Computer Jobs API
  slug: ample-computer-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-jobs-api-openapi.yml
- filename: ample-computer-mcp-api-openapi.yml
  format: yaml
  label: Ample Computer MCP API
  slug: ample-computer-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-mcp-api-openapi.yml
- filename: ample-computer-meta-api-openapi.yml
  format: yaml
  label: Ample Computer Meta API
  slug: ample-computer-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-meta-api-openapi.yml
- filename: ample-computer-operations-api-openapi.yml
  format: yaml
  label: Ample Computer Operations API
  slug: ample-computer-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-operations-api-openapi.yml
- filename: ample-computer-servers-api-openapi.yml
  format: yaml
  label: Ample Computer Servers API
  slug: ample-computer-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-servers-api-openapi.yml
- filename: ample-computer-volumes-api-openapi.yml
  format: yaml
  label: Ample Computer Volumes API
  slug: ample-computer-volumes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-volumes-api-openapi.yml
- filename: ample-computer-workspaces-api-openapi.yml
  format: yaml
  label: Ample Computer Workspaces API
  slug: ample-computer-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ample-computer/openapi/ample-computer-workspaces-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Ample Computer Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: Ample Computer secures its APIs with http and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: Ample Computer
provider_slug: ample-computer
scheme_count: 3
schemes:
- description: Access token from POST /v1/auth/signup or POST /oauth/token, or a scoped API token issued by the CLI.
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/ample-computer-openapi.yml
  type: http
- description: Client credentials issued by POST /v1/auth/signup. Include resource=https://api.ample.computer/mcp when the token is for MCP.
  flows:
  - flow: clientCredentials
    scopes: 9
    tokenUrl: https://api.ample.computer/oauth/token
  name: oauthClientCredentials
  sources:
  - openapi/ample-computer-openapi.yml
  type: oauth2
- description: 'Documented in auth.md (not declared in the OpenAPI): app hosts that link a person''s account use the authorization-code flow with PKCE (S256 only); clients use a client ID metadata document or register with POST https://api.ample.computer/oauth/register (RFC 7591). Refresh tokens rotate on every use for public clients.'
  flows:
  - authorizationUrl: https://api.ample.computer/oauth/authorize
    flow: authorizationCode
    pkce: S256 only
    tokenUrl: https://api.ample.computer/oauth/token
  name: oauthAuthorizationCodePKCE
  sources:
  - https://ample.computer/auth.md
  type: oauth2
slug: ample-computer-authentication
source_filename: ample-computer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://ample.computer/auth.md\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - clientCredentials\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Access token from POST /v1/auth/signup or POST /oauth/token, or a scoped API token issued by the\n    CLI.\n  sources:\n  - openapi/ample-computer-openapi.yml\n- name: oauthClientCredentials\n  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.ample.computer/oauth/token\n    scopes: 9\n  description: Client credentials issued by POST /v1/auth/signup. Include resource=https://api.ample.computer/mcp\n    when the token is for MCP.\n  sources:\n  - openapi/ample-computer-openapi.yml\n- name: oauthAuthorizationCodePKCE\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.ample.computer/oauth/authorize\n    tokenUrl: https://api.ample.computer/oauth/token\n    pkce: S256 only\n\
  \  description: 'Documented in auth.md (not declared in the OpenAPI): app hosts that link a person''s account use\n    the authorization-code flow with PKCE (S256 only); clients use a client ID metadata document or register with\n    POST https://api.ample.computer/oauth/register (RFC 7591). Refresh tokens rotate on every use for public clients.'\n  sources:\n  - https://ample.computer/auth.md\ndocs: https://ample.computer/auth.md\nderived_from: openapi/ample-computer-openapi.yml\ntoken_lifetime: Access tokens last at most 15 minutes and are bound to the resource.\ndiscovery:\n  oauth_protected_resource: https://api.ample.computer/.well-known/oauth-protected-resource\n  oauth_authorization_server: https://api.ample.computer/.well-known/oauth-authorization-server\n  api_catalog: https://ample.computer/.well-known/api-catalog\nregistration: Self-serve anonymous registration via POST https://api.ample.computer/v1/auth/signup with a request_key;\n  unclaimed accounts expire after 48 hours.\n\
  revocation:\n- DELETE https://api.ample.computer/v1/auth/tokens/{id} revokes an API token.\n- DELETE https://api.ample.computer/v1/auth/agents/{id} revokes an agent credential and every token derived from\n  it.\n- POST https://api.ample.computer/oauth/revoke ends an authorization-code grant.\n"
source_yaml_url: https://artifacts.apis.io/ample-computer/authentication/ample-computer-authentication.yml
summary_line: http/oauth2 · 3 schemes
tags:
- Company
- Cloud Hosting
- Deployment
- AI Agents
- MCP
- Database
- Platform-as-a-Service
- Infrastructure
---
