---
anonymous_access: false
api_key_in: []
api_specs:
- filename: wowsql-com-openapi-generated.yml
  format: yaml
  label: WoWSQL Technologies Private Limited API
  slug: wowsql-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wowsql-com/openapi/_ae-authored/wowsql-com-openapi-generated.yml
auth_types: []
description: Authentication methods for WoWSQL projects
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: WoWSQL Technologies Private Limited Authentication
name_suffix: Authentication
oauth_flows: []
overview: WoWSQL Technologies Private Limited declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: WoWSQL Technologies Private Limited
provider_slug: wowsql-com
scheme_count: 4
schemes:
- evidence: Send your anon key in the apikey header (the official SDKs do this for you).
  header: apikey
  location: header
  name: apikey
  type: apiKey
- evidence: 'GET /me Headers: Authorization: Bearer ACCESS_TOKEN'
  header: Authorization
  location: header
  name: Bearer
  type: http-bearer
- authorize_url: https://api.wowsql.com/api/v1/auth/oauth/authorize
  evidence: WoWSQL Auth runs the OAuth 2.0 authorization-code flow for you on your project host
  flows:
  - authorization_code
  how_to_obtain: Create an OAuth client in the project dashboard (Settings → OAuth) to get a client ID and client secret.
  name: OAuth for Projects
  scopes:
  - read
  - write
  type: oauth2
- authorize_url: https://api.wowsql.com/api/v1/auth/oauth/authorize
  evidence: Standard OAuth 2.0 authorization code grant with a confidential client (client ID and client secret).
  flows:
  - authorization_code
  how_to_obtain: Create an OAuth client in the dashboard (Settings → OAuth) to obtain a client ID and client secret.
  name: Sign in with WoWSQL (OAuth Connect)
  scopes:
  - read
  - write
  type: oauth2
slug: wowsql-com-authentication
source_filename: wowsql-com-authentication.yml
source_heading: Authentication Profile
source_url: https://wowsql.com/docs/overview/authentication
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://wowsql.com/docs/overview/authentication\nsources:\n- https://wowsql.com/docs/overview/authentication\n- https://wowsql.com/docs/oauth/oauth-for-projects\n- https://wowsql.com/docs/oauth/oauth-connect\n- https://wowsql.com/docs/cli/authentication\ndescription: Authentication methods for WoWSQL projects\nschemes:\n- type: apiKey\n  name: apikey\n  evidence: Send your anon key in the apikey header (the official SDKs do this for you).\n  location: header\n  header: apikey\n- type: http-bearer\n  name: Bearer\n  evidence: 'GET /me Headers: Authorization: Bearer ACCESS_TOKEN'\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth for Projects\n  evidence: WoWSQL Auth runs the OAuth 2.0 authorization-code flow for you on your project host\n  flows:\n  - authorization_code\n  authorize_url: https://api.wowsql.com/api/v1/auth/oauth/authorize\n  scopes:\n  - read\n\
  \  - write\n  how_to_obtain: Create an OAuth client in the project dashboard (Settings → OAuth) to get a client ID and client secret.\n- type: oauth2\n  name: Sign in with WoWSQL (OAuth Connect)\n  evidence: Standard OAuth 2.0 authorization code grant with a confidential client (client ID and client secret).\n  flows:\n  - authorization_code\n  authorize_url: https://api.wowsql.com/api/v1/auth/oauth/authorize\n  scopes:\n  - read\n  - write\n  how_to_obtain: Create an OAuth client in the dashboard (Settings → OAuth) to obtain a client ID and client secret.\ndocs: https://wowsql.com/docs/overview/authentication\n"
source_yaml_url: https://artifacts.apis.io/wowsql-com/authentication/wowsql-com-authentication.yml
summary_line: 4 schemes
tags:
- BaaS
- PostgreSQL
- Backend
- Indian
- Supabase-alternative
---
