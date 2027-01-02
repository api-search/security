---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Swayable Authentication
name_suffix: Authentication
oauth_flows: []
overview: Swayable declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Swayable
provider_slug: swayable
scheme_count: 2
schemes:
- applies_to:
  - REST https://results.swayable.com/v1
  - MCP https://results.swayable.com/mcp (command-line clients)
  header: Authorization
  in: header
  issuance: Ask your Swayable Client Success Manager; each person gets their own key
  name: apiKeyBearer
  scheme: bearer
  self_serve: false
  type: http
- applies_to:
  - MCP https://results.swayable.com/mcp (Claude, ChatGPT, Gemini Enterprise)
  authorization_server: https://soothing-delight-66.authkit.app
  evidence: https://results.swayable.com/.well-known/oauth-protected-resource
  identity_provider: WorkOS (AuthKit)
  name: oauth2
  scopes_supported:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
slug: swayable-authentication
source_filename: swayable-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://www.swayable.com/docs/tools-and-rest-api-reference/\n- https://www.swayable.com/docs/quickstart/\n- https://results.swayable.com/.well-known/oauth-protected-resource\ndocs: https://www.swayable.com/docs/tools-and-rest-api-reference/\nsummary: 'REST takes Authorization: Bearer YOUR_API_KEY on every request. MCP takes the same header, or a sign-in (OAuth) from Claude, ChatGPT or Gemini Enterprise. Keys are personal, issued by the customer''s Swayable Client Success Manager, and are separate from the Swayable sign-in.'\nschemes:\n- name: apiKeyBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to:\n  - REST https://results.swayable.com/v1\n  - MCP https://results.swayable.com/mcp (command-line clients)\n  issuance: Ask your Swayable Client Success Manager; each person gets their own key\n  self_serve: false\n- name: oauth2\n  type: oauth2\n  applies_to:\n  - MCP https://results.swayable.com/mcp\
  \ (Claude, ChatGPT, Gemini Enterprise)\n  authorization_server: https://soothing-delight-66.authkit.app\n  identity_provider: WorkOS (AuthKit)\n  scopes_supported:\n  - openid\n  - profile\n  - email\n  - offline_access\n  evidence: https://results.swayable.com/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/swayable/authentication/swayable-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Creative Testing
- Advertising
- Market Research
- Analytics
- MCP
- Brand Measurement
---
