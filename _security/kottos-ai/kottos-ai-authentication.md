---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: Kottos AI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kottos AI declares 5 security scheme(s) across its OpenAPI definitions.
provider_name: Kottos AI
provider_slug: kottos-ai
scheme_count: 5
schemes:
- applies_to: https://api.kottos.ai
  description: Account token shown once on the account page or made on the user's computer by the agent (only its SHA-256 hash is stored). Claude Code sends it via ANTHROPIC_CUSTOM_HEADERS; replacing a token stops the old one within about a minute.
  in: header
  key_prefix: kb_live_
  name: Kottos AI token (header)
  parameter: x-kottos-key
  type: apiKey
- applies_to: https://api.kottos.ai/v1
  description: 'OpenAI-compatible clients pass the Kottos key as api_key: client = OpenAI(base_url="https://api.kottos.ai/v1", api_key=KOTTOS_KEY).'
  name: Kottos AI token (OpenAI client api_key)
  scheme: bearer
  type: http
- description: The caller's own provider login or API key travels with each request; the gateway forwards it and never stores it.
  name: Provider key passthrough
  type: passthrough
- applies_to: https://account.kottos.ai/mcp
  authorization_endpoint: https://kottos-ai.cloudflareaccess.com/cdn-cgi/access/oauth/authorization
  description: Sign-in by email code, GitHub or Google through Cloudflare Access; protected-resource metadata served at /.well-known/oauth-protected-resource/mcp.
  dynamic_client_registration: true
  grant_types:
  - authorization_code
  - refresh_token
  - urn:ietf:params:oauth:grant-type:device_code
  issuer: https://kottos-ai.cloudflareaccess.com
  name: Account MCP OAuth
  pkce: S256
  token_endpoint: https://kottos-ai.cloudflareaccess.com/cdn-cgi/access/oauth/token
  type: oauth2
- applies_to: https://data.kottos.ai/mcp
  description: No account or key.
  name: Observatory MCP
  type: none
slug: kottos-ai-authentication
source_filename: kottos-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://kottos.ai/trial.html; https://kottos.ai/hosted.html; https://kottos.ai/mcp.html; https://kottos.ai/terms.html; https://account.kottos.ai/.well-known/oauth-authorization-server\ndocs: https://kottos.ai/mcp.html\nschemes:\n- name: Kottos AI token (header)\n  type: apiKey\n  in: header\n  parameter: x-kottos-key\n  applies_to: https://api.kottos.ai\n  key_prefix: kb_live_\n  description: Account token shown once on the account page or made on the user's computer by the agent (only its SHA-256 hash is stored). Claude Code sends it via ANTHROPIC_CUSTOM_HEADERS; replacing a token stops the old one within about a minute.\n- name: Kottos AI token (OpenAI client api_key)\n  type: http\n  scheme: bearer\n  applies_to: https://api.kottos.ai/v1\n  description: 'OpenAI-compatible clients pass the Kottos key as api_key: client = OpenAI(base_url=\"https://api.kottos.ai/v1\", api_key=KOTTOS_KEY).'\n- name: Provider key passthrough\n\
  \  type: passthrough\n  description: The caller's own provider login or API key travels with each request; the gateway forwards it and never stores it.\n- name: Account MCP OAuth\n  type: oauth2\n  applies_to: https://account.kottos.ai/mcp\n  issuer: https://kottos-ai.cloudflareaccess.com\n  authorization_endpoint: https://kottos-ai.cloudflareaccess.com/cdn-cgi/access/oauth/authorization\n  token_endpoint: https://kottos-ai.cloudflareaccess.com/cdn-cgi/access/oauth/token\n  grant_types:\n  - authorization_code\n  - refresh_token\n  - urn:ietf:params:oauth:grant-type:device_code\n  pkce: S256\n  dynamic_client_registration: true\n  description: Sign-in by email code, GitHub or Google through Cloudflare Access; protected-resource metadata served at /.well-known/oauth-protected-resource/mcp.\n- name: Observatory MCP\n  type: none\n  applies_to: https://data.kottos.ai/mcp\n  description: No account or key.\n"
source_yaml_url: https://artifacts.apis.io/kottos-ai/authentication/kottos-ai-authentication.yml
summary_line: 5 schemes
tags:
- Company
- Artificial Intelligence
- LLM Gateway
- Inference
- Observability
- MCP
- Routing
- Open Source
---
