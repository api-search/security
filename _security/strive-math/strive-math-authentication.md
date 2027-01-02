---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Strive Math Authentication
name_suffix: Authentication
oauth_flows: []
overview: Strive Math declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Strive Math
provider_slug: strive-math
scheme_count: 2
schemes:
- applies_to: https://mcp.strivemath.org/mcp
  authorization_servers:
  - https://ezpwmmfaodhpebjbmury.supabase.co/auth/v1
  bearer_methods:
  - header
  evidence: https://mcp.strivemath.org/.well-known/oauth-protected-resource
  name: Strive account OAuth (MCP)
  note: An unauthenticated MCP initialize returns 401 with WWW-Authenticate Bearer resource_metadata pointing at the protected-resource document (OAuth 2.0 Protected Resource Metadata, RFC 9728). Docs say "You need a Strive account. If you don't have one, you can sign up, or continue with Google, on the Strive sign-in page during setup."
  scopes:
  - openid
  - profile
  - email
  type: oauth2
- applies_to: ChatGPT app directory listing
  name: ChatGPT app (no sign-in)
  note: Docs say "No sign-in is needed in ChatGPT. Your worksheets are kept in a private Strive workspace linked to your ChatGPT account."
  type: platform-delegated
slug: strive-math-authentication
source_filename: strive-math-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Strive Math authentication\ngenerated: '2026-12-23'\nmethod: searched\nsource: https://www.strivemath.com/pdf/docs\ndocs: https://www.strivemath.com/pdf/docs#claude\nschemes:\n- name: Strive account OAuth (MCP)\n  type: oauth2\n  applies_to: https://mcp.strivemath.org/mcp\n  authorization_servers:\n  - https://ezpwmmfaodhpebjbmury.supabase.co/auth/v1\n  scopes: [openid, profile, email]\n  bearer_methods: [header]\n  evidence: https://mcp.strivemath.org/.well-known/oauth-protected-resource\n  note: An unauthenticated MCP initialize returns 401 with WWW-Authenticate Bearer resource_metadata pointing at the protected-resource document (OAuth 2.0 Protected Resource Metadata, RFC 9728). Docs say \"You need a Strive account. If you don't have one, you can sign up, or continue with Google, on the Strive sign-in page during setup.\"\n- name: ChatGPT app (no sign-in)\n  type: platform-delegated\n  applies_to: ChatGPT app directory listing\n  note: Docs say \"No sign-in is needed\
  \ in ChatGPT. Your worksheets are kept in a private Strive workspace linked to your ChatGPT account.\"\n"
source_yaml_url: https://artifacts.apis.io/strive-math/authentication/strive-math-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Education
- EdTech
- Mathematics
- Coding Education
- MCP
- Worksheets
- Tutoring
---
