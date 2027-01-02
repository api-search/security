---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Floot Authentication
name_suffix: Authentication
oauth_flows: []
overview: Floot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Floot
provider_slug: floot-app
scheme_count: 1
schemes:
- applies_to: Floot MCP Server
  authorization_url: https://floot.com/mcp-authorize
  bearer_methods:
  - header
  dynamic_client_registration: true
  flow: authorizationCode
  grant_types:
  - authorization_code
  - refresh_token
  issuer: https://mcp.floot.com
  name: floot-mcp-oauth
  note: RFC 8414 authorization-server metadata and RFC 9728 protected-resource metadata served anonymously; WWW-Authenticate names the resource metadata. No scopes are advertised. Build actions are charged to the Floot account that authorized the connector (docs/integrations/build-actions).
  pkce: S256
  protected_resource: https://mcp.floot.com/mcp
  registration_url: https://mcp.floot.com/register
  scopes: []
  token_endpoint_auth_methods:
  - none
  token_url: https://mcp.floot.com/token
  type: oauth2
slug: floot-app-authentication
source_filename: floot-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource:\n- https://mcp.floot.com/.well-known/oauth-authorization-server\n- https://mcp.floot.com/.well-known/oauth-protected-resource\n- https://floot.com/docs/integrations/other-mcp-clients\ndocs: https://floot.com/docs/integrations/other-mcp-clients\nschemes:\n- name: floot-mcp-oauth\n  type: oauth2\n  flow: authorizationCode\n  pkce: S256\n  issuer: https://mcp.floot.com\n  authorization_url: https://floot.com/mcp-authorize\n  token_url: https://mcp.floot.com/token\n  registration_url: https://mcp.floot.com/register\n  dynamic_client_registration: true\n  grant_types:\n  - authorization_code\n  - refresh_token\n  token_endpoint_auth_methods:\n  - none\n  scopes: []\n  bearer_methods:\n  - header\n  protected_resource: https://mcp.floot.com/mcp\n  applies_to: Floot MCP Server\n  note: RFC 8414 authorization-server metadata and RFC 9728 protected-resource metadata served anonymously; WWW-Authenticate names the resource metadata. No\
  \ scopes are advertised. Build actions are charged\n    to the Floot account that authorized the connector (docs/integrations/build-actions).\n"
source_yaml_url: https://artifacts.apis.io/floot-app/authentication/floot-app-authentication.yml
summary_line: 1 scheme
tags:
- Company
- App Builder
- MCP
- Artificial Intelligence
- Low-Code
- Hosting
- Full-Stack
- Developer Tools
---
