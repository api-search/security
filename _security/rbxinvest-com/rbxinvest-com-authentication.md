---
anonymous_access: false
api_key_in: []
api_specs:
- filename: rbxinvest-com-articles-api-openapi.yml
  format: yaml
  label: RBX Invest Articles API
  slug: rbxinvest-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-articles-api-openapi.yml
- filename: rbxinvest-com-creators-api-openapi.yml
  format: yaml
  label: RBX Invest Creators API
  slug: rbxinvest-com-creators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-creators-api-openapi.yml
- filename: rbxinvest-com-discovery-api-openapi.yml
  format: yaml
  label: RBX Invest Discovery API
  slug: rbxinvest-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-discovery-api-openapi.yml
- filename: rbxinvest-com-items-api-openapi.yml
  format: yaml
  label: RBX Invest Items API
  slug: rbxinvest-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-items-api-openapi.yml
- filename: rbxinvest-com-mcp-api-openapi.yml
  format: yaml
  label: RBX Invest MCP API
  slug: rbxinvest-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-mcp-api-openapi.yml
- filename: rbxinvest-com-pages-api-openapi.yml
  format: yaml
  label: RBX Invest Pages API
  slug: rbxinvest-com-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-pages-api-openapi.yml
- filename: rbxinvest-com-players-api-openapi.yml
  format: yaml
  label: RBX Invest Players API
  slug: rbxinvest-com-players-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rbxinvest-com/openapi/rbxinvest-com-players-api-openapi.yml
auth_types: []
description: RBX Invest uses Roblox OAuth 2.0 for account‑scoped access. The flow is initiated by a user at https://rbxinvest.com/auth and completed in a browser, resulting in a session JWT stored in the browser.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: RBX Invest Authentication
name_suffix: Authentication
oauth_flows: []
overview: RBX Invest declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: RBX Invest
provider_slug: rbxinvest-com
scheme_count: 1
schemes:
- evidence: Sign‑in is Roblox OAuth 2.0, started by a person at https://rbxinvest.com/auth and completed in a browser.
  flows:
  - authorization_code
  how_to_obtain: User clicks "Continue with Roblox" on RBX Invest, is redirected to Roblox's authorization server, approves the requested scopes, and Roblox redirects back with a token stored as a session JWT in the browser.
  name: Roblox OAuth 2.0
  scopes:
  - openid
  - profile
  - user.inventory-item:read
  type: oauth2
slug: rbxinvest-com-authentication
source_filename: rbxinvest-com-authentication.yml
source_heading: Authentication Profile
source_url: https://rbxinvest.com/articles/what-is-oauth-roblox-account-safety.md
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://rbxinvest.com/articles/what-is-oauth-roblox-account-safety.md\nsources:\n- https://rbxinvest.com/articles/what-is-oauth-roblox-account-safety.md\n- https://rbxinvest.com/auth.md\ndescription: RBX Invest uses Roblox OAuth 2.0 for account‑scoped access. The flow is initiated by a user at https://rbxinvest.com/auth and completed\n  in a browser, resulting in a session JWT stored in the browser.\nschemes:\n- type: oauth2\n  name: Roblox OAuth 2.0\n  evidence: Sign‑in is Roblox OAuth 2.0, started by a person at https://rbxinvest.com/auth and completed in a browser.\n  flows:\n  - authorization_code\n  scopes:\n  - openid\n  - profile\n  - user.inventory-item:read\n  how_to_obtain: User clicks \"Continue with Roblox\" on RBX Invest, is redirected to Roblox's authorization server, approves the requested scopes,\n    and Roblox redirects back with a token stored as a session JWT\
  \ in the browser.\ndocs: https://rbxinvest.com/articles/what-is-oauth-roblox-account-safety.md\n"
source_yaml_url: https://artifacts.apis.io/rbxinvest-com/authentication/rbxinvest-com-authentication.yml
summary_line: 1 scheme
tags:
- Roblox
- Collectibles
- Portfolio
- Market Data
- Trading Tools
---
