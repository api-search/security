---
anonymous_access: false
api_key_in: []
api_specs:
- filename: helixdb-cypher-api-openapi.yml
  format: yaml
  label: HelixDB Cypher API
  slug: helixdb-cypher-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-cypher-api-openapi.yml
- filename: helixdb-health-api-openapi.yml
  format: yaml
  label: HelixDB Health API
  slug: helixdb-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-health-api-openapi.yml
- filename: helixdb-ontologies-api-openapi.yml
  format: yaml
  label: HelixDB Ontologies API
  slug: helixdb-ontologies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-ontologies-api-openapi.yml
- filename: helixdb-queries-api-openapi.yml
  format: yaml
  label: HelixDB Queries API
  slug: helixdb-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-queries-api-openapi.yml
- filename: helixdb-sources-api-openapi.yml
  format: yaml
  label: HelixDB Sources API
  slug: helixdb-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-sources-api-openapi.yml
- filename: helixdb-sql-api-openapi.yml
  format: yaml
  label: HelixDB SQL API
  slug: helixdb-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/helixdb/openapi/helixdb-sql-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: HelixDB Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: HelixDB secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: HelixDB
provider_slug: helixdb
scheme_count: 2
schemes:
- description: 'Hosted: an hlxs_ service credential, or a partner app''s hlxpt_ access token (see partnerOAuth). Local: the install owner token.'
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/helixdb-foundry-openapi.yml
  - openapi/helixdb-openapi.yml
  type: http
- description: 'A partner app Helix registered (a confidential client: client_secret_basic, PKCE S256). The workspace owner or admin who approves it picks the workspace, the scopes and the sources it reads; its token reads as a grantee of those sources. Send the access token as a bearer. Access tokens last an hour; each refresh rotates the refresh token, so refresh one at a time per install. The authorization ser'
  flows:
  - authorizationUrl: https://mcp.dev.helix-db.com/apps/oauth/authorize
    flow: authorizationCode
    scopes: 3
    tokenUrl: https://mcp.dev.helix-db.com/apps/oauth/token
  name: partnerOAuth
  sources:
  - openapi/helixdb-foundry-openapi.yml
  type: oauth2
slug: helixdb-authentication
source_filename: helixdb-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.helix-db.com/auth.md\nderived_from: openapi/helixdb-foundry-openapi.yml, openapi/helixdb-openapi.yml\ndocs: https://www.helix-db.com/auth.md\ndocs_also:\n- https://docs.helix-db.com/database/helix-db/query-guides/http-api\n- https://docs.helix-db.com/cli/command-reference/auth\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: 'Hosted: an hlxs_ service credential, or a partner app''s hlxpt_ access token\n    (see partnerOAuth). Local: the install owner token.'\n  sources:\n  - openapi/helixdb-foundry-openapi.yml\n  - openapi/helixdb-openapi.yml\n- name: partnerOAuth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://mcp.dev.helix-db.com/apps/oauth/authorize\n    tokenUrl: https://mcp.dev.helix-db.com/apps/oauth/token\n    scopes: 3\n  description: 'A partner app Helix registered\
  \ (a confidential client: client_secret_basic,\n    PKCE S256). The workspace owner or admin who approves it picks the workspace, the scopes\n    and the sources it reads; its token reads as a grantee of those sources. Send the access\n    token as a bearer. Access tokens last an hour; each refresh rotates the refresh token, so\n    refresh one at a time per install. The authorization ser'\n  sources:\n  - openapi/helixdb-foundry-openapi.yml\ndocumented:\n- surface: Helix Cloud query gateways\n  scheme: 'Authorization: Bearer <cluster-api-key> plus X-Helix-Database-Id: <database-id>'\n  note: 'An authorized Helix Cloud user creates or rotates cluster API keys in the dashboard; read-only database keys can be created with `helix database key create --access read-only`.'\n- surface: Local HelixDB server\n  scheme: 'none'\n  note: 'Local HelixDB servers do not require authentication by default.'\n- surface: Helix MCP (https://mcp.helix-db.com/mcp)\n  scheme: 'OAuth via an OAuth-capable MCP\
  \ client (browser sign-in), discovered through RFC 9728 protected-resource metadata at https://mcp.helix-db.com/.well-known/oauth-protected-resource/mcp; registered agents send `Authorization: Bearer <access-token>`; workspace service credentials (hlxs_) are accepted as bearer tokens.'\n  note: 'An MCP 401 includes WWW-Authenticate with a resource_metadata link.'\n- surface: Helix Foundry API sources (send route)\n  scheme: 'hx_ev_ send token as a bearer'\n"
source_yaml_url: https://artifacts.apis.io/helixdb/authentication/helixdb-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Database
- Graph Database
- Vector Database
- AI Memory
- Business Intelligence
- Open Source
- AI Agents
---
