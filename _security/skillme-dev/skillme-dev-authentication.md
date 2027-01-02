---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Skill Me Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skill Me declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Skill Me
provider_slug: skillme-dev
scheme_count: 1
schemes:
- applies_to: https://skillme.dev/api/mcp
  authorization_endpoint: https://skillme.dev/api/oauth/authorize
  bearer_methods:
  - header
  discovery:
    authorization_server_metadata: https://skillme.dev/.well-known/oauth-authorization-server
    protected_resource_metadata: https://skillme.dev/.well-known/oauth-protected-resource
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_endpoint: https://skillme.dev/api/oauth/register
  scopes:
  - mcp
  - offline_access
  token_endpoint: https://skillme.dev/api/oauth/token
  token_endpoint_auth_methods:
  - none
  type: oauth2
slug: skillme-dev-authentication
source_filename: skillme-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: probed\nsource: https://skillme.dev/.well-known/oauth-authorization-server\ndocs: https://skillme.dev/connect\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  applies_to: https://skillme.dev/api/mcp\n  authorization_endpoint: https://skillme.dev/api/oauth/authorize\n  token_endpoint: https://skillme.dev/api/oauth/token\n  registration_endpoint: https://skillme.dev/api/oauth/register\n  grant_types: [authorization_code, refresh_token]\n  pkce: S256\n  token_endpoint_auth_methods: [none]\n  bearer_methods: [header]\n  scopes: [mcp, offline_access]\n  discovery:\n    protected_resource_metadata: https://skillme.dev/.well-known/oauth-protected-resource\n    authorization_server_metadata: https://skillme.dev/.well-known/oauth-authorization-server\nnotes: >-\n  Both discovery documents answered HTTP 200 to a GET on 2026-11-30; no authorization, token or registration\n  endpoint was called. The docs say that on the authorization\
  \ page a user can sign in to sync the library or\n  continue without an account (a persistent anonymous library). Since 2026-10-02, apps other than Claude get a\n  confirmation screen naming the app before connecting, and the one-time code works only once and only for\n  that app (https://skillme.dev/changelog). The connector moved to OAuth on 2026-07-02.\n"
source_yaml_url: https://artifacts.apis.io/skillme-dev/authentication/skillme-dev-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Agent Skills
- MCP
- AI Agents
- Developer Tools
- Prompt Library
---
