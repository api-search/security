---
anonymous_access: false
api_key_in: []
api_specs:
- filename: railway-app-asyncapi.yml
  format: yaml
  label: Railway Logs API
  slug: railway-app-logs-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/railway-app/asyncapi/railway-app-asyncapi.yml
- filename: railway-app-oauth-api-openapi.yml
  format: yaml
  label: Railway OAuth API
  slug: railway-app-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/railway-app/openapi/railway-app-oauth-api-openapi.yml
- filename: railway-app-graph-ql-api-openapi.yml
  format: yaml
  label: Railway Graph QL API
  slug: railway-app-graph-ql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/railway-app/openapi/railway-app-graph-ql-api-openapi.yml
auth_types: []
description: Authentication methods published by Railway
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Railway Authentication
name_suffix: Authentication
oauth_flows: []
overview: Railway declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Railway
provider_slug: railway-app
scheme_count: 1
schemes:
- authorize_url: https://backboard.railway.com/oauth/auth
  evidence: Login with Railway allows third‑party applications to authenticate users with their Railway account.
  flows:
  - authorization_code
  how_to_obtain: Create an OAuth app in your workspace's Developer settings to get a client ID and client secret.
  name: Login with Railway
  scopes:
  - openid
  - email
  - profile
  - offline_access
  type: oauth2
slug: railway-app-authentication
source_filename: railway-app-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.railway.com/access/multi-factor-authentication.md
source_yaml: "generated: '2026-12-12'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.railway.com/access/multi-factor-authentication.md\nsources:\n- https://docs.railway.com/access/multi-factor-authentication.md\n- https://docs.railway.com/integrations/oauth.md\n- https://docs.railway.com/integrations/oauth/quickstart.md\n- https://docs.railway.com/integrations/oauth/creating-an-app.md\ndescription: Authentication methods published by Railway\nschemes:\n- type: oauth2\n  name: Login with Railway\n  evidence: Login with Railway allows third‑party applications to authenticate users with their Railway account.\n  flows:\n  - authorization_code\n  authorize_url: https://backboard.railway.com/oauth/auth\n  scopes:\n  - openid\n  - email\n  - profile\n  - offline_access\n  how_to_obtain: Create an OAuth app in your workspace's Developer settings to get a client ID and client secret.\ndocs: https://docs.railway.com/access/multi-factor-authentication.md\nnote:\
  \ 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/railway-app/authentication/railway-app-authentication.yml
summary_line: 1 scheme
tags:
- Deployment
- Platform-as-a-Service
- Cloud
- Infrastructure
- GraphQL
- DevOps
- Real-Time
---
