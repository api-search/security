---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shortvidapi-com-comments-api-openapi.yml
  format: yaml
  label: ShortVid API Comments API
  slug: shortvidapi-com-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-comments-api-openapi.yml
- filename: shortvidapi-com-commercial-ads-api-openapi.yml
  format: yaml
  label: ShortVid API Commercial Ads API
  slug: shortvidapi-com-commercial-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-commercial-ads-api-openapi.yml
- filename: shortvidapi-com-creator-monetization-api-openapi.yml
  format: yaml
  label: ShortVid API Creator Monetization API
  slug: shortvidapi-com-creator-monetization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-creator-monetization-api-openapi.yml
- filename: shortvidapi-com-followers-api-openapi.yml
  format: yaml
  label: ShortVid API Followers API
  slug: shortvidapi-com-followers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-followers-api-openapi.yml
- filename: shortvidapi-com-hashtags-api-openapi.yml
  format: yaml
  label: ShortVid API Hashtags API
  slug: shortvidapi-com-hashtags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-hashtags-api-openapi.yml
- filename: shortvidapi-com-instagram-api-openapi.yml
  format: yaml
  label: ShortVid API Instagram API
  slug: shortvidapi-com-instagram-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-instagram-api-openapi.yml
- filename: shortvidapi-com-meta-facebook-ads-api-openapi.yml
  format: yaml
  label: ShortVid API Meta / Facebook Ads API
  slug: shortvidapi-com-meta-facebook-ads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-meta-facebook-ads-api-openapi.yml
- filename: shortvidapi-com-music-api-openapi.yml
  format: yaml
  label: ShortVid API Music API
  slug: shortvidapi-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-music-api-openapi.yml
- filename: shortvidapi-com-trending-api-openapi.yml
  format: yaml
  label: ShortVid API Trending API
  slug: shortvidapi-com-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-trending-api-openapi.yml
- filename: shortvidapi-com-users-api-openapi.yml
  format: yaml
  label: ShortVid API Users API
  slug: shortvidapi-com-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-users-api-openapi.yml
- filename: shortvidapi-com-videos-api-openapi.yml
  format: yaml
  label: ShortVid API Videos API
  slug: shortvidapi-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shortvidapi-com/openapi/shortvidapi-com-videos-api-openapi.yml
auth_types: []
description: 'Authentication — pass your API key in the x-api-key request header ( Authorization: Bearer tk_... is also supported).'
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: ShortVid API Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShortVid API declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: ShortVid API
provider_slug: shortvidapi-com
scheme_count: 4
schemes:
- evidence: 'Pass your API key in the x-api-key request header ( Authorization: Bearer tk_... is also supported).'
  header: x-api-key
  how_to_obtain: Get a free API key by signing up (1,500 free Credits) – the key is generated automatically.
  location: header
  name: x-api-key
  type: apiKey
- evidence: 'Pass your API key in the x-api-key request header ( Authorization: Bearer tk_... is also supported).'
  header: Authorization
  how_to_obtain: Use the same API key prefixed with "Bearer " in the Authorization header.
  location: header
  name: Authorization
  type: http-bearer
- asset: USDC
  evidence: No registration or API key needed. Any x402-compatible AI Agent or Wallet client can request https://api.shortvidapi.com/v1/... directly, sign a $0.002 Base Mainnet USDC payment against the HTTP 402 PAYMENT-REQUIRED challenge
  location: header
  name: x402 pay-per-call
  network: eip155:8453
  source: https://shortvidapi.com/llms.txt
  type: x402
- applies_to: https://mcp.shortvidapi.com/v1/mcp
  evidence: '1-Click Remote MCP OAuth 2.1 + PKCE Read-only scope: mcp:tools:read'
  name: MCP connector OAuth 2.1 + PKCE
  scopes:
  - mcp:tools:read
  source: https://shortvidapi.com/mcp
  type: oauth2
slug: shortvidapi-com-authentication
source_filename: shortvidapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://shortvidapi.com/guides/tiktok-display-api
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://shortvidapi.com/guides/tiktok-display-api\nsources:\n- https://shortvidapi.com/guides/tiktok-display-api\n- https://shortvidapi.com/docs\n- https://shortvidapi.com/llms.txt\n- https://shortvidapi.com/mcp\ndescription: 'Authentication — pass your API key in the x-api-key request header ( Authorization: Bearer tk_... is also supported).'\nschemes:\n- type: apiKey\n  name: x-api-key\n  evidence: 'Pass your API key in the x-api-key request header ( Authorization: Bearer tk_... is also supported).'\n  location: header\n  header: x-api-key\n  how_to_obtain: Get a free API key by signing up (1,500 free Credits) – the key is generated automatically.\n- type: http-bearer\n  name: Authorization\n  evidence: 'Pass your API key in the x-api-key request header ( Authorization: Bearer tk_... is also supported).'\n  location: header\n  header: Authorization\n  how_to_obtain: Use the same\
  \ API key prefixed with \"Bearer \" in the Authorization header.\n- type: x402\n  name: x402 pay-per-call\n  location: header\n  evidence: No registration or API key needed. Any x402-compatible AI Agent or Wallet client can request https://api.shortvidapi.com/v1/... directly, sign a $0.002 Base Mainnet USDC payment against the HTTP 402 PAYMENT-REQUIRED challenge\n  source: https://shortvidapi.com/llms.txt\n  network: eip155:8453\n  asset: USDC\n- type: oauth2\n  name: MCP connector OAuth 2.1 + PKCE\n  applies_to: https://mcp.shortvidapi.com/v1/mcp\n  evidence: '1-Click Remote MCP OAuth 2.1 + PKCE Read-only scope: mcp:tools:read'\n  source: https://shortvidapi.com/mcp\n  scopes:\n  - mcp:tools:read\ndocs: https://shortvidapi.com/guides/tiktok-display-api\nkey_prefix: tk_\nnotes: A key can be provisioned headlessly via documented POST endpoints on api.shortvidapi.com/api/auth/* (email OTP); these were read from docs and not called.\n"
source_yaml_url: https://artifacts.apis.io/shortvidapi-com/authentication/shortvidapi-com-authentication.yml
summary_line: 4 schemes
tags:
- Company
- TikTok
- Instagram
- Short-Form Video
- Social Media Data
- Ad Intelligence
- MCP
- x402
- Creator Economy
---
