---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: BrightLanding Authentication
name_suffix: Authentication
oauth_flows: []
overview: BrightLanding declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: BrightLanding
provider_slug: brightlanding-io
scheme_count: 2
schemes:
- authorization_url: https://app.brightlanding.io/oauth/authorize
  evidence: https://app.brightlanding.io/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  - refresh_token
  name: oauth2
  pkce: S256
  registration_url: https://app.brightlanding.io/oauth/register
  scopes:
  - read
  - write
  - offline_access
  token_lifetime: Les connecteurs OAuth reçoivent un jeton d’une heure, renouvelé par un jeton de 30 jours qui change à chaque usage.
  token_url: https://app.brightlanding.io/oauth/token
  type: oauth2
- evidence: https://brightlanding.io/fr/produit/mcp-api/
  format: Bearer bl_…
  header: Authorization
  key_prefix: bl_
  name: apiKey
  scheme: bearer
  storage: Clés préfixe bl_, stockées hachées
  type: http
slug: brightlanding-io-authentication
source_filename: brightlanding-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://brightlanding.io/fr/produit/mcp-api/\n- https://brightlanding.io/fr/securite/\n- https://app.brightlanding.io/.well-known/oauth-authorization-server\ndocs: https://brightlanding.io/fr/produit/mcp-api/\nsummary: OAuth 2.0 authorization code with PKCE (S256) and dynamic client registration for MCP connectors; bearer API keys prefixed bl_ for agents and scripts. Same rights as the key creator.\nschemes:\n- name: oauth2\n  type: oauth2\n  flows:\n  - authorization_code\n  - refresh_token\n  authorization_url: https://app.brightlanding.io/oauth/authorize\n  token_url: https://app.brightlanding.io/oauth/token\n  registration_url: https://app.brightlanding.io/oauth/register\n  pkce: S256\n  scopes:\n  - read\n  - write\n  - offline_access\n  token_lifetime: Les connecteurs OAuth reçoivent un jeton d’une heure, renouvelé par un jeton de 30 jours qui change à chaque usage.\n  evidence: https://app.brightlanding.io/.well-known/oauth-authorization-server\n\
  - name: apiKey\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: Bearer bl_…\n  key_prefix: bl_\n  storage: Clés préfixe bl_, stockées hachées\n  evidence: https://brightlanding.io/fr/produit/mcp-api/\n"
source_yaml_url: https://artifacts.apis.io/brightlanding-io/authentication/brightlanding-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Generative Engine Optimization
- AI Visibility
- SEO
- Marketing Analytics
- MCP
- Brand Monitoring
- France
---
