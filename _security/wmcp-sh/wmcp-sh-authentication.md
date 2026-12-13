---
anonymous_access: false
api_key_in: []
auth_types: []
description: WebMCP provides an OAuth 2.1 authentication flow with PKCE for agents via its Token Vault Gateway.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: WebMCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: WebMCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: WebMCP
provider_slug: wmcp-sh
scheme_count: 1
schemes:
- authorize_url: https://wmcp.sh/api/v1/oauth/authorize
  evidence: The modern standard for secure agent auth relies on a Token Vault Exchange Gateway using OAuth 2.1 with PKCE (Proof Key for Code Exchange).
  flows:
  - authorization_code
  how_to_obtain: Register the app with wmcp.sh, then generate an authorization URL using the PKCE code challenge; the user authorizes and the gateway returns a scoped session token.
  name: wmcp Token Vault OAuth
  type: oauth2
slug: wmcp-sh-authentication
source_filename: wmcp-sh-authentication.yml
source_heading: Authentication Profile
source_url: https://wmcp.sh/blog/oauth-as-a-service-for-ai-agents
source_yaml: "generated: '2026-11-29'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://wmcp.sh/blog/oauth-as-a-service-for-ai-agents\nsources:\n- https://wmcp.sh/blog/oauth-as-a-service-for-ai-agents\n- https://wmcp.sh/blog/token-vaults-secure-agent-authorization\ndescription: WebMCP provides an OAuth 2.1 authentication flow with PKCE for agents via its Token Vault Gateway.\nschemes:\n- type: oauth2\n  name: wmcp Token Vault OAuth\n  evidence: The modern standard for secure agent auth relies on a Token Vault Exchange Gateway using OAuth 2.1 with PKCE (Proof Key for Code Exchange).\n  flows:\n  - authorization_code\n  authorize_url: https://wmcp.sh/api/v1/oauth/authorize\n  how_to_obtain: Register the app with wmcp.sh, then generate an authorization URL using the PKCE code challenge; the user authorizes and the\n    gateway returns a scoped session token.\nnote: The token endpoint used to exchange the authorization code is https://wmcp.sh/api/v1/oauth/token\
  \ (POST). No other authentication schemes\n  are described on the provided pages.\ndocs: https://wmcp.sh/blog/oauth-as-a-service-for-ai-agents\n"
source_yaml_url: https://artifacts.apis.io/wmcp-sh/authentication/wmcp-sh-authentication.yml
summary_line: 1 scheme
tags:
- MCP
- Shopper‑side tools
- Shopify
- OpenAPI
- AI shopping agents
- E‑commerce Integration
---
