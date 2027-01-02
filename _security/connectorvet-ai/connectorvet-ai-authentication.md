---
anonymous_access: false
api_key_in: []
api_specs:
- filename: connectorvet-ai-check-api-openapi.yml
  format: yaml
  label: connectorvet Check API
  slug: connectorvet-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectorvet-ai/openapi/connectorvet-ai-check-api-openapi.yml
- filename: connectorvet-ai-history-api-openapi.yml
  format: yaml
  label: connectorvet History API
  slug: connectorvet-ai-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectorvet-ai/openapi/connectorvet-ai-history-api-openapi.yml
- filename: connectorvet-ai-report-api-openapi.yml
  format: yaml
  label: connectorvet Report API
  slug: connectorvet-ai-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/connectorvet-ai/openapi/connectorvet-ai-report-api-openapi.yml
auth_types: []
description: Authentication methods used by MCP agents as described in the connectorvet documentation.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: connectorvet Authentication
name_suffix: Authentication
oauth_flows: []
overview: connectorvet declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: connectorvet
provider_slug: connectorvet-ai
scheme_count: 3
schemes:
- evidence: VS Code (GitHub Copilot) signs in three ways, in this order.
  flows:
  - authorization_code
  how_to_obtain: Uses built‑in sign‑in for GitHub or Microsoft Entra, otherwise uses a client ID metadata document (https://vscode.dev/oauth/client-metadata.json) or dynamic client registration with PKCE S256 on every authorization request and a refresh token.
  name: VS Code (GitHub Copilot)
  type: oauth2
- evidence: Grok Build uses the authorization code flow with PKCE, discovers your server through protected resource metadata and resource indicators, and registers as a public client with no secret when you offer dynamic client registration.
  flows:
  - authorization_code
  how_to_obtain: Registers as a public client via dynamic client registration (no client secret) and uses PKCE; refresh tokens are used to renew access tokens.
  name: Grok Build (Cursor)
  type: oauth2
- evidence: Claude Code signs in from your own machine and receives the callback on http://localhost with a random port at /callback.
  flows:
  - authorization_code
  how_to_obtain: Registers via dynamic client registration or client ID metadata document; uses loopback redirect (http://localhost:PORT/callback) with PKCE and requires HTTPS token endpoint.
  name: Claude Code
  type: oauth2
slug: connectorvet-ai-authentication
source_filename: connectorvet-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://connectorvet.ai/guides/vs-code-copilot-mcp-oauth
source_yaml: "generated: '2026-12-19'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://connectorvet.ai/guides/vs-code-copilot-mcp-oauth\nsources:\n- https://connectorvet.ai/guides/vs-code-copilot-mcp-oauth\n- https://connectorvet.ai/guides/grok-build-cursor-mcp-oauth\n- https://connectorvet.ai/guides/mcp-oauth-redirect-uri-not-allowed\n- https://connectorvet.ai/guides/claude-code-mcp-oauth-errors\ndescription: Authentication methods used by MCP agents as described in the connectorvet documentation.\nschemes:\n- type: oauth2\n  name: VS Code (GitHub Copilot)\n  evidence: VS Code (GitHub Copilot) signs in three ways, in this order.\n  flows:\n  - authorization_code\n  how_to_obtain: Uses built‑in sign‑in for GitHub or Microsoft Entra, otherwise uses a client ID metadata document (https://vscode.dev/oauth/client-metadata.json)\n    or dynamic client registration with PKCE S256 on every authorization request and a refresh token.\n- type: oauth2\n  name: Grok Build\
  \ (Cursor)\n  evidence: Grok Build uses the authorization code flow with PKCE, discovers your server through protected resource metadata and resource indicators,\n    and registers as a public client with no secret when you offer dynamic client registration.\n  flows:\n  - authorization_code\n  how_to_obtain: Registers as a public client via dynamic client registration (no client secret) and uses PKCE; refresh tokens are used to renew\n    access tokens.\n- type: oauth2\n  name: Claude Code\n  evidence: Claude Code signs in from your own machine and receives the callback on http://localhost with a random port at /callback.\n  flows:\n  - authorization_code\n  how_to_obtain: Registers via dynamic client registration or client ID metadata document; uses loopback redirect (http://localhost:PORT/callback)\n    with PKCE and requires HTTPS token endpoint.\ndocs: https://connectorvet.ai/guides/vs-code-copilot-mcp-oauth\n"
source_yaml_url: https://artifacts.apis.io/connectorvet-ai/authentication/connectorvet-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- Monitoring
- Security
- MCP
---
