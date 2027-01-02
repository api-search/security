---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ObsessionDB Authentication
name_suffix: Authentication
oauth_flows: []
overview: ObsessionDB declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ObsessionDB
provider_slug: obsessiondb
scheme_count: 2
schemes:
- bearer_methods:
  - header
  description: OAuth 2.1 with dynamic client registration and PKCE. The first time an agent connects it registers itself, opens a browser and sends the user to console.obsessiondb.com to sign in and approve. Tokens see only services in organizations the user belongs to; connections are revocable from the console.
  evidence:
  - http_status: 200
    url: https://console-api.obsessiondb.com/.well-known/oauth-authorization-server
  - http_status: 200
    url: https://console-api.obsessiondb.com/.well-known/oauth-protected-resource
  - http_status: 200
    url: https://console-api.obsessiondb.com/.well-known/openid-configuration
  flows:
    authorizationCode:
      authorizationUrl: https://console-api.obsessiondb.com/api/auth/mcp/authorize
      pkce: S256
      refresh: true
      registrationUrl: https://console-api.obsessiondb.com/api/auth/mcp/register
      tokenUrl: https://console-api.obsessiondb.com/api/auth/mcp/token
  name: mcp-oauth
  surface: https://console-api.obsessiondb.com/mcp
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - none
  type: oauth2
- description: Data-plane connections use ordinary ClickHouse username/password credentials over TLS, taken from the service's connection details in the dashboard (host, port and credentials).
  docs: https://obsessiondb.com/docs/drivers-and-clients
  name: clickhouse-credentials
  scheme: basic
  surface: per-service ClickHouse native TCP and HTTP(S) interfaces
  type: http
slug: obsessiondb-authentication
source_filename: obsessiondb-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: ObsessionDB authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://obsessiondb.com/docs/mcp-server\ndocs: https://obsessiondb.com/docs/mcp-server\nschemes:\n- name: mcp-oauth\n  type: oauth2\n  surface: https://console-api.obsessiondb.com/mcp\n  description: >-\n    OAuth 2.1 with dynamic client registration and PKCE. The first time an agent connects it registers\n    itself, opens a browser and sends the user to console.obsessiondb.com to sign in and approve. Tokens\n    see only services in organizations the user belongs to; connections are revocable from the console.\n  flows:\n    authorizationCode:\n      authorizationUrl: https://console-api.obsessiondb.com/api/auth/mcp/authorize\n      tokenUrl: https://console-api.obsessiondb.com/api/auth/mcp/token\n      registrationUrl: https://console-api.obsessiondb.com/api/auth/mcp/register\n      refresh: true\n      pkce: S256\n  token_endpoint_auth_methods: [client_secret_basic, client_secret_post,\
  \ none]\n  bearer_methods: [header]\n  evidence:\n  - {url: 'https://console-api.obsessiondb.com/.well-known/oauth-authorization-server', http_status: 200}\n  - {url: 'https://console-api.obsessiondb.com/.well-known/oauth-protected-resource', http_status: 200}\n  - {url: 'https://console-api.obsessiondb.com/.well-known/openid-configuration', http_status: 200}\n- name: clickhouse-credentials\n  type: http\n  scheme: basic\n  surface: per-service ClickHouse native TCP and HTTP(S) interfaces\n  description: >-\n    Data-plane connections use ordinary ClickHouse username/password credentials over TLS, taken from\n    the service's connection details in the dashboard (host, port and credentials).\n  docs: https://obsessiondb.com/docs/drivers-and-clients\n"
source_yaml_url: https://artifacts.apis.io/obsessiondb/authentication/obsessiondb-authentication.yml
summary_line: 2 schemes
tags:
- Company
- ClickHouse
- Database
- Data Warehouse
- Analytics
- OLAP
- MCP
- Agents
- Cloud
- Schema Management
---
