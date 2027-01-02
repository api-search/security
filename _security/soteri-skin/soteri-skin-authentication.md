---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Soteri Skin Authentication
name_suffix: Authentication
oauth_flows: []
overview: Soteri Skin declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Soteri Skin
provider_slug: soteri-skin
scheme_count: 2
schemes:
- applies_to: https://soteriskin.com/api/ucp/mcp tools/list and catalog tools
  evidence: tools/list returned HTTP 200 without credentials (2026-12-23)
  name: Anonymous UCP MCP access
  type: none
- authorization_endpoint: https://shopify.com/authentication/56744509599/oauth/authorize
  bearer_methods_supported:
  - header
  dpop_signing_alg_values_supported:
  - ES256
  - RS256
  flows:
  - authorization_code
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:jwt-bearer
  issuer: https://shopify.com/authentication/56744509599
  name: Shopify customer account OAuth 2.0
  note: Read from the published authorization-server metadata only; no token or authorization endpoint was called.
  pkce:
  - S256
  token_endpoint: https://shopify.com/authentication/56744509599/oauth/token
  token_endpoint_auth_methods:
  - client_secret_basic
  - client_secret_post
  - private_key_jwt
  type: oauth2
slug: soteri-skin-authentication
source_filename: soteri-skin-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Soteri Skin authentication\ngenerated: '2026-12-23'\nmethod: probed\nsource: https://soteriskin.com/.well-known/oauth-protected-resource; https://soteriskin.com/.well-known/oauth-authorization-server\nschemes:\n- name: Anonymous UCP MCP access\n  type: none\n  applies_to: https://soteriskin.com/api/ucp/mcp tools/list and catalog tools\n  evidence: tools/list returned HTTP 200 without credentials (2026-12-23)\n- name: Shopify customer account OAuth 2.0\n  type: oauth2\n  flows:\n  - authorization_code\n  issuer: https://shopify.com/authentication/56744509599\n  authorization_endpoint: https://shopify.com/authentication/56744509599/oauth/authorize\n  token_endpoint: https://shopify.com/authentication/56744509599/oauth/token\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:jwt-bearer\n  pkce:\n  - S256\n  dpop_signing_alg_values_supported:\n  - ES256\n  - RS256\n  token_endpoint_auth_methods:\n  - client_secret_basic\n  - client_secret_post\n\
  \  - private_key_jwt\n  bearer_methods_supported:\n  - header\n  note: Read from the published authorization-server metadata only; no token or authorization endpoint was called.\nagent_identification: 'llms.txt: server-to-server agents must use Web Bot Auth (https://shopify.dev/docs/api/storefront#identifying-bots-with-web-bot-auth).'\n"
source_yaml_url: https://artifacts.apis.io/soteri-skin/authentication/soteri-skin-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Skincare
- Eczema
- Health
- E-Commerce
- Direct to Consumer
- Universal Commerce Protocol
- MCP
- Shopify
---
