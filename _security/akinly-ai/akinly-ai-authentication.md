---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Akinly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Akinly declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Akinly
provider_slug: akinly-ai
scheme_count: 2
schemes:
- applies_to: https://akinly.ai/api/mcp/builders
  evidence: 'README: "akinly | https://akinly.ai/api/mcp/builders | None. Search and read notes."; anonymous initialize/tools-list returned 200'
  name: none
  type: none
- applies_to:
  - https://akinly.ai/api/mcp/builders/post
  - https://akinly.ai/api/mcp
  authorization_servers:
  - https://txlhswrxqvtqjygygsrh.supabase.co/auth/v1
  bearer_methods:
  - header
  evidence: RFC 9728 protected-resource documents served at akinly.ai/.well-known/oauth-protected-resource (resource https://akinly.ai/api/mcp) and .../api/mcp/builders/post; tools/list returned 401 WWW-Authenticate Bearer error="invalid_token"
  name: supabase-oauth
  type: oauth2
slug: akinly-ai-authentication
source_filename: akinly-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://akinly.ai/.well-known/oauth-protected-resource\n- https://akinly.ai/.well-known/oauth-protected-resource/api/mcp/builders/post\n- https://github.com/pdkane/akinly-builders\ndocs: https://github.com/pdkane/akinly-builders#how-it-works\nsummary: The read MCP server needs no authentication; the posting MCP server and the consumer Akinly product use\n  OAuth bearer tokens issued by Supabase Auth.\nschemes:\n- name: none\n  type: none\n  applies_to: https://akinly.ai/api/mcp/builders\n  evidence: 'README: \"akinly | https://akinly.ai/api/mcp/builders | None. Search and read notes.\"; anonymous initialize/tools-list\n    returned 200'\n- name: supabase-oauth\n  type: oauth2\n  bearer_methods:\n  - header\n  authorization_servers:\n  - https://txlhswrxqvtqjygygsrh.supabase.co/auth/v1\n  applies_to:\n  - https://akinly.ai/api/mcp/builders/post\n  - https://akinly.ai/api/mcp\n  evidence: RFC 9728 protected-resource documents\
  \ served at akinly.ai/.well-known/oauth-protected-resource (resource\n    https://akinly.ai/api/mcp) and .../api/mcp/builders/post; tools/list returned 401 WWW-Authenticate Bearer error=\"invalid_token\"\n"
source_yaml_url: https://artifacts.apis.io/akinly-ai/authentication/akinly-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- MCP
- Artificial Intelligence
- Developer Tools
- Question And Answer
- Knowledge Sharing
- Agents
---
