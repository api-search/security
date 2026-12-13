---
anonymous_access: false
api_key_in: []
api_specs:
- filename: springroll-dev-applications-api-openapi.yml
  format: yaml
  label: SpringRoll Applications API
  slug: springroll-dev-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-applications-api-openapi.yml
- filename: springroll-dev-approvals-api-openapi.yml
  format: yaml
  label: SpringRoll Approvals API
  slug: springroll-dev-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-approvals-api-openapi.yml
- filename: springroll-dev-audit-api-openapi.yml
  format: yaml
  label: SpringRoll Audit API
  slug: springroll-dev-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-audit-api-openapi.yml
- filename: springroll-dev-data-access-api-openapi.yml
  format: yaml
  label: SpringRoll Data access API
  slug: springroll-dev-data-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-data-access-api-openapi.yml
- filename: springroll-dev-deployments-api-openapi.yml
  format: yaml
  label: SpringRoll Deployments API
  slug: springroll-dev-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-deployments-api-openapi.yml
- filename: springroll-dev-discovery-api-openapi.yml
  format: yaml
  label: SpringRoll Discovery API
  slug: springroll-dev-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-discovery-api-openapi.yml
- filename: springroll-dev-mcp-api-openapi.yml
  format: yaml
  label: SpringRoll MCP API
  slug: springroll-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-mcp-api-openapi.yml
- filename: springroll-dev-releases-api-openapi.yml
  format: yaml
  label: SpringRoll Releases API
  slug: springroll-dev-releases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/springroll-dev/openapi/springroll-dev-releases-api-openapi.yml
auth_types: []
description: Authentication methods published by SpringRoll for the MCP API.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SpringRoll Authentication
name_suffix: Authentication
oauth_flows: []
overview: SpringRoll declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SpringRoll
provider_slug: springroll-dev
scheme_count: 2
schemes:
- authorize_url: https://springroll.dev/oauth/authorize
  evidence: Sign-in is OAuth with PKCE in the browser. No key or secret is pasted into the agent or the project.
  flows:
  - authorization_code
  how_to_obtain: Clients publish an OAuth client ID metadata document (using its HTTPS URL as client_id) or register at https://springroll.dev/api/oauth/register.
  name: SpringRoll OAuth
  scopes:
  - springboard:agent
  - springroll:read
  - springroll:deploy
  - springroll:write
  - springroll:confirm
  - openid
  - profile
  - email
  type: oauth2
- evidence: 'Send it as Authorization: Bearer sbp_… . Copy it when it is created; the full token is shown once.'
  header: Authorization
  how_to_obtain: Create an agent token via the account menu → Manual configuration; the token is displayed once upon creation.
  location: header
  name: Agent token
  type: http-bearer
slug: springroll-dev-authentication
source_filename: springroll-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://springroll.dev/.well-known/oauth-authorization-server
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://springroll.dev/.well-known/oauth-authorization-server\nsources:\n- https://springroll.dev/.well-known/oauth-authorization-server\n- https://springroll.dev/.well-known/oauth-protected-resource\n- https://springroll.dev/blog/mcp-oauth-security\n- https://springroll.dev/docs/api\ndescription: Authentication methods published by SpringRoll for the MCP API.\nschemes:\n- type: oauth2\n  name: SpringRoll OAuth\n  evidence: Sign-in is OAuth with PKCE in the browser. No key or secret is pasted into the agent or the project.\n  flows:\n  - authorization_code\n  authorize_url: https://springroll.dev/oauth/authorize\n  scopes:\n  - springboard:agent\n  - springroll:read\n  - springroll:deploy\n  - springroll:write\n  - springroll:confirm\n  - openid\n  - profile\n  - email\n  how_to_obtain: Clients publish an OAuth client ID metadata document (using its HTTPS URL as client_id) or register\
  \ at https://springroll.dev/api/oauth/register.\n- type: http-bearer\n  name: Agent token\n  evidence: 'Send it as Authorization: Bearer sbp_… . Copy it when it is created; the full token is shown once.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create an agent token via the account menu → Manual configuration; the token is displayed once upon creation.\ndocs: https://springroll.dev/.well-known/oauth-authorization-server\n"
source_yaml_url: https://artifacts.apis.io/springroll-dev/authentication/springroll-dev-authentication.yml
summary_line: 2 schemes
tags:
- Platform
- Artificial Intelligence
- Deployment
- Internal Apps
- Security
---
