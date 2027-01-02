---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Guest Logic Authentication
name_suffix: Authentication
oauth_flows: []
overview: Guest Logic declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Guest Logic
provider_slug: guestlogic-ai
scheme_count: 2
schemes:
- authorization_endpoint: https://gjvormpzaspcpzohqlan.supabase.co/auth/v1/oauth/authorize
  flow: authorizationCode
  issuer: https://gjvormpzaspcpzohqlan.supabase.co/auth/v1
  name: oauth2
  note: An assistant holds a sign-in the owner approved, never a password
  protected_resource_metadata: https://guestlogic.ai/.well-known/oauth-protected-resource
  scopes:
  - openid
  - email
  - profile
  token_endpoint: https://gjvormpzaspcpzohqlan.supabase.co/auth/v1/oauth/token
  type: oauth2
- header: Authorization
  managed_at: Settings › Integrations › Agent access
  name: company-api-key
  note: 'Other software uses a key the owner makes there and can revoke, sent as Authorization: Bearer <key> to the same address; shown once, only its fingerprint kept'
  scheme: bearer
  type: http
slug: guestlogic-ai-authentication
source_filename: guestlogic-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://guestlogic.ai/connect\n- https://guestlogic.ai/.well-known/oauth-protected-resource\n- https://guestlogic.ai/.well-known/oauth-authorization-server\ndocs: https://guestlogic.ai/connect\nsummary: The MCP server at https://guestlogic.ai/mcp takes either an OAuth sign-in the hotel owner approves (authorization server on Supabase Auth) or an owner-made company API key sent as a bearer token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorizationCode\n  authorization_endpoint: https://gjvormpzaspcpzohqlan.supabase.co/auth/v1/oauth/authorize\n  token_endpoint: https://gjvormpzaspcpzohqlan.supabase.co/auth/v1/oauth/token\n  issuer: https://gjvormpzaspcpzohqlan.supabase.co/auth/v1\n  scopes:\n  - openid\n  - email\n  - profile\n  protected_resource_metadata: https://guestlogic.ai/.well-known/oauth-protected-resource\n  note: An assistant holds a sign-in the owner approved, never a password\n- name: company-api-key\n\
  \  type: http\n  scheme: bearer\n  header: Authorization\n  note: 'Other software uses a key the owner makes there and can revoke, sent as Authorization: Bearer <key> to the same address; shown once, only its fingerprint kept'\n  managed_at: Settings › Integrations › Agent access\n"
source_yaml_url: https://artifacts.apis.io/guestlogic-ai/authentication/guestlogic-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Hospitality
- Hotels
- Property Management System
- MCP
- Travel
- Reservations
- AI Agents
---
