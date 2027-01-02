---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BlogFactory Authentication
name_suffix: Authentication
oauth_flows: []
overview: BlogFactory declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BlogFactory
provider_slug: blogfactory-io
scheme_count: 2
schemes:
- authorization_server: https://speedy-guide-19.authkit.app
  bearer_methods:
  - header
  name: OAuth via protected-resource discovery
  note: BlogFactory grants site-bound content:read, drafts:write and publish:draft capabilities from the approved consent.
  protected_resource_metadata: https://blogfactory.io/.well-known/oauth-protected-resource
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
- env_var: BLOGFACTORY_MCP_TOKEN
  key_prefix: bf_mcp_
  name: Personal connection token
  note: Created in Control -> MCP Connections for one site, shown once, stored hashed; keep it in the client environment, never in a prompt.
  scheme: bearer
  type: http
slug: blogfactory-io-authentication
source_filename: blogfactory-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://blogfactory.io/docs/mcp/\n- https://blogfactory.io/agent.md\n- https://blogfactory.io/.well-known/oauth-protected-resource\ndocs: https://blogfactory.io/docs/mcp/\nsummary: The MCP endpoint is an OAuth protected resource. OAuth (WorkOS AuthKit, discovered via protected-resource metadata) is the recommended\n  path; a personal site-scoped connection token sent as a Bearer token is the advanced fallback.\nschemes:\n- type: oauth2\n  name: OAuth via protected-resource discovery\n  authorization_server: https://speedy-guide-19.authkit.app\n  protected_resource_metadata: https://blogfactory.io/.well-known/oauth-protected-resource\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  bearer_methods:\n  - header\n  note: BlogFactory grants site-bound content:read, drafts:write and publish:draft capabilities from the approved consent.\n- type: http\n  scheme: bearer\n  name: Personal connection token\n  key_prefix:\
  \ bf_mcp_\n  env_var: BLOGFACTORY_MCP_TOKEN\n  note: Created in Control -> MCP Connections for one site, shown once, stored hashed; keep it in the client environment, never in a prompt.\n"
source_yaml_url: https://artifacts.apis.io/blogfactory-io/authentication/blogfactory-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Content Management
- Content Operations
- SEO
- MCP
- AI Agents
- Open Source
- Blogging
---
