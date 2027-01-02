---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: InvoiceThem Authentication
name_suffix: Authentication
oauth_flows: []
overview: InvoiceThem declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: InvoiceThem
provider_slug: invoicethem-io
scheme_count: 2
schemes:
- flows:
  - authorization_code
  - refresh_token
  - device_code
  - token_exchange
  issuer: https://cozy-solar-42.authkit.app
  name: oauth2
  note: During the OAuth flow the user chooses "Read only" or "Read and draft"; new users can sign up inside the flow.
  pkce:
  - S256
  protected_resource_metadata: https://api.invoicethem.io/.well-known/oauth-protected-resource
  registration_endpoint: https://cozy-solar-42.authkit.app/oauth2/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  type: oauth2
- created_at: Profile > API keys
  header: Authorization
  key_prefix: it_live_
  name: apiKey
  note: The user ticks each permission when creating the key; the key is shown once and stored hashed.
  scheme: bearer
  type: http
slug: invoicethem-io-authentication
source_filename: invoicethem-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://invoicethem.io/agents\n- https://invoicethem.io/llms.txt\n- https://api.invoicethem.io/.well-known/oauth-protected-resource\n- https://api.invoicethem.io/.well-known/oauth-authorization-server\ndocs: https://invoicethem.io/agents\nsummary: The InvoiceThem MCP server accepts either OAuth 2.0 (authorization code with PKCE via a\n  WorkOS AuthKit authorization server, with dynamic client registration) or a personal API key sent\n  as a Bearer token.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows: [authorization_code, refresh_token, device_code, token_exchange]\n  issuer: https://cozy-solar-42.authkit.app\n  registration_endpoint: https://cozy-solar-42.authkit.app/oauth2/register\n  pkce: [S256]\n  scopes: [openid, profile, email, offline_access]\n  protected_resource_metadata: https://api.invoicethem.io/.well-known/oauth-protected-resource\n  note: During the OAuth flow the user chooses \"Read only\" or \"Read and\
  \ draft\"; new users can sign up inside the flow.\n- name: apiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  key_prefix: it_live_\n  created_at: Profile > API keys\n  note: The user ticks each permission when creating the key; the key is shown once and stored hashed.\n"
source_yaml_url: https://artifacts.apis.io/invoicethem-io/authentication/invoicethem-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Invoicing
- Freelancers
- Billing
- Accounting
- MCP
- AI Agents
---
