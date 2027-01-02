---
anonymous_access: false
api_key_in: []
api_specs:
- filename: naive-openapi-generated.yml
  format: yaml
  label: Naïve API
  slug: naive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/naive/openapi/_ae-authored/naive-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Naïve Authentication
name_suffix: Authentication
oauth_flows: []
overview: Naïve declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Naïve
provider_slug: naive
scheme_count: 3
schemes:
- evidence: Yes. For remote servers that need authorization, the MCP specification uses OAuth 2.1 with PKCE.
  flows:
  - authorization_code
  how_to_obtain: Client opens a browser, signs in, approves, and receives an access token and refresh token.
  name: OAuth 2.1 with PKCE
  type: oauth2
- evidence: On Naive, an API key ( sk_live_... ) works at /v1/mcp and every tool call is checked against that key's grants.
  header: Authorization
  how_to_obtain: User creates a static key in the Naive dashboard and pastes it or sets it as an environment variable.
  location: header
  name: API key
  type: apiKey
- evidence: A token scoped to the MCP endpoint, often with a tool allowlist, minutes to days, then it expires.
  header: Authorization
  how_to_obtain: Minted with the Naive CLI (naive mcp create) and provided as a bearer token.
  location: header
  name: Short‑lived MCP token
  type: http-bearer
slug: naive-authentication
source_filename: naive-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.usenaive.ai/signup
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.usenaive.ai/signup\nsources:\n- https://developers.usenaive.ai/signup\n- https://usenaive.ai/blogs/mcp-server-authentication\n- https://usenaive.ai/blogs/mcp-server-authentication.md\n- https://usenaive.ai/blogs/why-api-keys-should-never-enter-llm-context\nschemes:\n- type: oauth2\n  name: OAuth 2.1 with PKCE\n  evidence: Yes. For remote servers that need authorization, the MCP specification uses OAuth 2.1 with PKCE.\n  flows:\n  - authorization_code\n  how_to_obtain: Client opens a browser, signs in, approves, and receives an access token and refresh token.\n- type: apiKey\n  name: API key\n  evidence: On Naive, an API key ( sk_live_... ) works at /v1/mcp and every tool call is checked against that key's grants.\n  location: header\n  header: Authorization\n  how_to_obtain: User creates a static key in the Naive dashboard and pastes it or sets it as an environment\
  \ variable.\n- type: http-bearer\n  name: Short‑lived MCP token\n  evidence: A token scoped to the MCP endpoint, often with a tool allowlist, minutes to days, then it expires.\n  location: header\n  header: Authorization\n  how_to_obtain: Minted with the Naive CLI (naive mcp create) and provided as a bearer token.\ndocs: https://developers.usenaive.ai/signup\n"
source_yaml_url: https://artifacts.apis.io/naive/authentication/naive-authentication.yml
summary_line: 3 schemes
tags:
- Software-as-a-Service
- Mobile App
- Game Development
- Video Clipping
- AI Agents
- Platform
---
