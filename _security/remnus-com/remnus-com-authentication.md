---
anonymous_access: false
api_key_in: []
api_specs:
- filename: remnus-com-openapi-generated.yml
  format: yaml
  label: Remnus API
  slug: remnus-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remnus-com/openapi/_ae-authored/remnus-com-openapi-generated.yml
auth_types: []
description: Remnus supports OAuth 2.1 with PKCE and personal access tokens (PATs) for authentication.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Remnus Authentication
name_suffix: Authentication
oauth_flows: []
overview: Remnus declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Remnus
provider_slug: remnus-com
scheme_count: 2
schemes:
- evidence: 'Remnus supports two ways for an agent to authenticate to the MCP endpoint: OAuth 2.1 (recommended) and personal access tokens (PATs).'
  flows:
  - authorization_code
  how_to_obtain: The client dynamically registers itself (RFC 7591, POST /api/oauth/register), opens the browser to the Remnus consent screen, and exchanges an authorization code (PKCE S256) for tokens.
  name: OAuth 2.1 + PKCE
  scopes:
  - read
  - write
  type: oauth2
- evidence: 'All MCP requests using a PAT must include it in the Authorization header: Authorization: Bearer rmns_xxxxxxxxxxxxxxxx'
  how_to_obtain: Mint a static bearer token from the AI Agents panel → Connect editor → Advanced (workspace owners or platform admins only).
  name: Personal Access Token (PAT)
  scopes:
  - read
  - write
  type: http-bearer
slug: remnus-com-authentication
source_filename: remnus-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.remnus.com/wiki/authentication
source_yaml: "generated: '2026-11-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.remnus.com/wiki/authentication\nsources:\n- https://www.remnus.com/wiki/authentication\n- https://www.remnus.com/docs/mcp-security-guide\n- https://www.remnus.com/docs/mcp-security-guide\n- https://www.remnus.com/wiki/token-efficient-usage\ndescription: Remnus supports OAuth 2.1 with PKCE and personal access tokens (PATs) for authentication.\nschemes:\n- type: oauth2\n  name: OAuth 2.1 + PKCE\n  evidence: 'Remnus supports two ways for an agent to authenticate to the MCP endpoint: OAuth 2.1 (recommended) and personal access tokens (PATs).'\n  flows:\n  - authorization_code\n  scopes:\n  - read\n  - write\n  how_to_obtain: The client dynamically registers itself (RFC 7591, POST /api/oauth/register), opens the browser to the Remnus consent screen,\n    and exchanges an authorization code (PKCE S256) for tokens.\n- type: http-bearer\n  name: Personal Access Token (PAT)\n\
  \  evidence: 'All MCP requests using a PAT must include it in the Authorization header: Authorization: Bearer rmns_xxxxxxxxxxxxxxxx'\n  scopes:\n  - read\n  - write\n  how_to_obtain: Mint a static bearer token from the AI Agents panel → Connect editor → Advanced (workspace owners or platform admins only).\ndocs: https://www.remnus.com/wiki/authentication\n"
source_yaml_url: https://artifacts.apis.io/remnus-com/authentication/remnus-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Collaboration
- Project Management
- Open Source
---
