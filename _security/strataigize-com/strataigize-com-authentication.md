---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Strataigize Authentication
name_suffix: Authentication
oauth_flows: []
overview: Strataigize declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Strataigize
provider_slug: strataigize-com
scheme_count: 3
schemes:
- applies_to:
  - MCP read tools
  - A2A agent
  - llms.txt
  - content-index.json
  - Markdown twins
  name: none
  type: none
- applies_to:
  - https://mcp.strataigize.com/audit-request
  - https://www.strataigize.com/api/audit-request
  - MCP tool request_growth_audit
  bearer_methods:
  - header
  flows:
    clientCredentials:
      scopes:
        audit:request: Submit a growth consultation request on behalf of a human
      tokenUrl: https://mcp.strataigize.com/oauth/token
  issuer: https://www.strataigize.com
  jwks_uri: https://mcp.strataigize.com/oauth/jwks
  metadata:
  - https://www.strataigize.com/.well-known/oauth-authorization-server
  - https://www.strataigize.com/.well-known/oauth-protected-resource
  - https://mcp.strataigize.com/.well-known/oauth-protected-resource
  name: oauth2-client-credentials
  registration: open
  registration_endpoint: https://mcp.strataigize.com/oauth/register
  token_endpoint_auth_methods:
  - client_secret_post
  - client_secret_basic
  token_format: ES256 JWT, valid one hour, audience https://mcp.strataigize.com
  type: oauth2
- direction: outbound (Strataigize agents sign their own requests)
  key_directory: https://www.strataigize.com/.well-known/http-message-signatures-directory
  name: web-bot-auth
  type: http-message-signatures
slug: strataigize-com-authentication
source_filename: strataigize-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.strataigize.com/auth.md\ndocs: https://www.strataigize.com/auth.md\nsummary: Every read surface (MCP read tools, A2A agent, llms.txt, content index, Markdown twins) needs no credentials. The single write path, the audit request (MCP tool request_growth_audit or POST /audit-request), requires an OAuth 2.0 bearer token obtained\n  with the client_credentials grant after open, stateless dynamic client registration. Not OpenID Connect.\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - MCP read tools\n  - A2A agent\n  - llms.txt\n  - content-index.json\n  - Markdown twins\n- name: oauth2-client-credentials\n  type: oauth2\n  flows:\n    clientCredentials:\n      tokenUrl: https://mcp.strataigize.com/oauth/token\n      scopes:\n        audit:request: Submit a growth consultation request on behalf of a human\n  registration_endpoint: https://mcp.strataigize.com/oauth/register\n  registration: open\n  jwks_uri:\
  \ https://mcp.strataigize.com/oauth/jwks\n  token_endpoint_auth_methods:\n  - client_secret_post\n  - client_secret_basic\n  token_format: ES256 JWT, valid one hour, audience https://mcp.strataigize.com\n  issuer: https://www.strataigize.com\n  bearer_methods:\n  - header\n  metadata:\n  - https://www.strataigize.com/.well-known/oauth-authorization-server\n  - https://www.strataigize.com/.well-known/oauth-protected-resource\n  - https://mcp.strataigize.com/.well-known/oauth-protected-resource\n  applies_to:\n  - https://mcp.strataigize.com/audit-request\n  - https://www.strataigize.com/api/audit-request\n  - MCP tool request_growth_audit\n- name: web-bot-auth\n  type: http-message-signatures\n  direction: outbound (Strataigize agents sign their own requests)\n  key_directory: https://www.strataigize.com/.well-known/http-message-signatures-directory\n"
source_yaml_url: https://artifacts.apis.io/strataigize-com/authentication/strataigize-com-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Marketing
- Performance Marketing
- Mobile App Marketing
- AI Automation
- Generative Engine Optimization
- MCP
- A2A
- Agency
---
