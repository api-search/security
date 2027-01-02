---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ClothingAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ClothingAI declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ClothingAI
provider_slug: clothingai-app
scheme_count: 2
schemes:
- applies_to: https://clothingai.app/mcp
  authorization_url: https://clothingai.app/api/auth/mcp/authorize
  flow: authorization_code
  issuer: https://clothingai.app
  name: oauth2
  pkce: true
  registration_endpoint: https://clothingai.app/api/auth/mcp/register
  scopes:
  - openid
  - profile
  - email
  - offline_access
  token_url: https://clothingai.app/api/auth/mcp/token
  type: oauth2
- applies_to: https://clothingai.app/mcp
  description: Scripts and headless agents can send an API key from Settings → API keys as a bearer header instead of OAuth. API keys come with any paid plan or pack.
  name: api-key-bearer
  scheme: bearer
  type: http
slug: clothingai-app-authentication
source_filename: clothingai-app-authentication.yml
source_heading: Authentication Profile
source_url: https://clothingai.app/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-12-21'\nmethod: searched\nsource: https://clothingai.app/mcp-server.md\ndocs: https://clothingai.app/mcp-server\nsources:\n- https://clothingai.app/.well-known/oauth-protected-resource\n- https://clothingai.app/.well-known/oauth-authorization-server\nschemes:\n- name: oauth2\n  type: oauth2\n  flow: authorization_code\n  pkce: true\n  issuer: https://clothingai.app\n  authorization_url: https://clothingai.app/api/auth/mcp/authorize\n  token_url: https://clothingai.app/api/auth/mcp/token\n  registration_endpoint: https://clothingai.app/api/auth/mcp/register\n  scopes: [openid, profile, email, offline_access]\n  applies_to: https://clothingai.app/mcp\n- name: api-key-bearer\n  type: http\n  scheme: bearer\n  description: Scripts and headless agents can send an API key from Settings → API keys as a bearer header instead of OAuth. API keys come with any paid plan or pack.\n  applies_to: https://clothingai.app/mcp\n"
source_yaml_url: https://artifacts.apis.io/clothingai-app/authentication/clothingai-app-authentication.yml
summary_line: 2 schemes
tags:
- AI clothes changer
- Virtual Try-On
- Image Editing
- Fashion
- MCP
---
