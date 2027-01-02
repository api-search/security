---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Siftly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Siftly declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Siftly
provider_slug: siftly
scheme_count: 1
schemes:
- applies_to: https://mcp.siftly.ai/mcp
  authorization_servers:
  - https://clerk.siftlyhq.com/
  bearer_methods:
  - header
  dynamic_client_registration: true
  evidence: '"No API key, client ID, or client secret — sign-in uses your existing Siftly login." (docs); WWW-Authenticate Bearer resource_metadata on a 401 (probed 2026-12-23)'
  name: Siftly MCP OAuth
  scopes:
  - user:org:read
  type: oauth2
slug: siftly-authentication
source_filename: siftly-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://docs.siftly.ai/mcp/connect.md\n- https://mcp.siftly.ai/.well-known/oauth-protected-resource/mcp\ndocs: https://docs.siftly.ai/mcp/connect.md\nsummary: Siftly publishes no public REST API. Its programmatic surface is the hosted MCP server, which uses OAuth 2.0 (sign in with a Siftly account; authorization server clerk.siftlyhq.com, advertised through RFC 9728 protected-resource metadata). No API keys, client IDs or secrets are issued — clients register automatically.\nschemes:\n- name: Siftly MCP OAuth\n  type: oauth2\n  applies_to: https://mcp.siftly.ai/mcp\n  authorization_servers:\n  - https://clerk.siftlyhq.com/\n  scopes:\n  - user:org:read\n  bearer_methods:\n  - header\n  dynamic_client_registration: true\n  evidence: '\"No API key, client ID, or client secret — sign-in uses your existing Siftly login.\" (docs); WWW-Authenticate Bearer resource_metadata on a 401 (probed 2026-12-23)'\n"
source_yaml_url: https://artifacts.apis.io/siftly/authentication/siftly-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Generative Engine Optimization
- AI Search
- Marketing
- SEO
- Brand Monitoring
- Content Generation
- MCP
---
