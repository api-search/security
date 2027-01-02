---
anonymous_access: false
api_key_in: []
api_specs:
- filename: featurebase-app-openapi-generated.yml
  format: yaml
  label: Featurebase API
  slug: featurebase-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/featurebase-app/openapi/_ae-authored/featurebase-app-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Featurebase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Featurebase declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Featurebase
provider_slug: featurebase-app
scheme_count: 3
schemes:
- description: 'All API requests require an API key: Authorization: Bearer <api-key>. Keys are created under Settings -> Developers -> API; manual keys are unscoped with full v2 access.'
  name: bearerAuth
  scheme: bearer
  type: http
- description: Call the API with OIDC instead of an API key.
  docs: https://help.featurebase.app/articles/6192746-call-the-api-with-oidc-instead-of-an-api-key
  name: oidc
  type: openIdConnect
- authorization_endpoint: https://auth.featurebase.app/oauth/authorize
  authorization_server: https://auth.featurebase.app
  description: OAuth for the hosted MCP connector; tokens carry mcp:read or mcp:write.
  metadata: https://auth.featurebase.app/.well-known/oauth-authorization-server
  name: mcpOAuth
  token_endpoint: https://auth.featurebase.app/oauth/token
  type: oauth2
slug: featurebase-app-authentication
source_filename: featurebase-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Featurebase authentication\ngenerated: '2026-12-18'\nmethod: searched\nsource: https://help.featurebase.app/api-reference/authentication.md\ndocs: https://help.featurebase.app/api-reference/authentication\nschemes:\n  - name: bearerAuth\n    type: http\n    scheme: bearer\n    description: 'All API requests require an API key: Authorization: Bearer <api-key>. Keys are created under Settings -> Developers -> API; manual keys are unscoped with full v2 access.'\n  - name: oidc\n    type: openIdConnect\n    description: Call the API with OIDC instead of an API key.\n    docs: https://help.featurebase.app/articles/6192746-call-the-api-with-oidc-instead-of-an-api-key\n  - name: mcpOAuth\n    type: oauth2\n    description: OAuth for the hosted MCP connector; tokens carry mcp:read or mcp:write.\n    authorization_server: https://auth.featurebase.app\n    authorization_endpoint: https://auth.featurebase.app/oauth/authorize\n    token_endpoint: https://auth.featurebase.app/oauth/token\n\
  \    metadata: https://auth.featurebase.app/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/featurebase-app/authentication/featurebase-app-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Customer Feedback
- Customer Service
- Help Desk
- Changelog
- Roadmaps
- MCP
- Webhook
- AI Agents
---
