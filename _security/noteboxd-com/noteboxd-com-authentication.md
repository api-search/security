---
anonymous_access: false
api_key_in: []
api_specs:
- filename: noteboxd-com-v1-openapi.json
  format: json
  label: Noteboxd Public API V1 API
  slug: noteboxd-public-api-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/noteboxd-com/openapi/_original/noteboxd-com-v1-openapi.json
auth_types: []
description: Authentication methods for Noteboxd APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Noteboxd Authentication
name_suffix: Authentication
oauth_flows: []
overview: Noteboxd declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Noteboxd
provider_slug: noteboxd-com
scheme_count: 2
schemes:
- evidence: 'Every authenticated request to the Noteboxd fragrance and perfume developer API ( https://api.noteboxd.com/v2 ) requires a developer project key in the Authorization header: Authorization : Bearer nb_live_YOUR_KEY'
  header: Authorization
  how_to_obtain: Create a project and generate a key in the Developer Portal; the plaintext key (nb_live_ followed by 64 hex characters) is shown once at creation.
  location: header
  name: Bearer token
  type: http-bearer
- evidence: Authenticate with the Noteboxd MCP server using OAuth 2.1 in your browser or a personal account API key.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Use the standard 401 Unauthorized response containing a WWW-Authenticate header pointing to https://mcp.noteboxd.com/.well-known/oauth-protected-resource to start the OAuth flow; dynamic client registration is supported at https://www.noteboxd.com/api/auth/oauth2/register.
  location: header
  name: OAuth 2.1
  scopes:
  - openid
  - profile
  - email
  - offline_access
  - noteboxd:account:read
  type: oauth2
slug: noteboxd-com-authentication
source_filename: noteboxd-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.noteboxd.com/authentication
source_yaml: "generated: '2026-12-08'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.noteboxd.com/authentication\nsources:\n- https://docs.noteboxd.com/authentication\n- https://docs.noteboxd.com/mcp/authentication\n- https://docs.noteboxd.com/quickstart\ndescription: Authentication methods for Noteboxd APIs\nschemes:\n- type: http-bearer\n  name: Bearer token\n  evidence: 'Every authenticated request to the Noteboxd fragrance and perfume developer API ( https://api.noteboxd.com/v2 ) requires a developer\n    project key in the Authorization header: Authorization : Bearer nb_live_YOUR_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a project and generate a key in the Developer Portal; the plaintext key (nb_live_ followed by 64 hex characters) is shown\n    once at creation.\n- type: oauth2\n  name: OAuth 2.1\n  evidence: Authenticate with the Noteboxd MCP server using OAuth 2.1 in your browser or a personal account API key.\n\
  \  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  scopes:\n  - openid\n  - profile\n  - email\n  - offline_access\n  - noteboxd:account:read\n  how_to_obtain: Use the standard 401 Unauthorized response containing a WWW-Authenticate header pointing to https://mcp.noteboxd.com/.well-known/oauth-protected-resource\n    to start the OAuth flow; dynamic client registration is supported at https://www.noteboxd.com/api/auth/oauth2/register.\ndocs: https://docs.noteboxd.com/authentication\n"
source_yaml_url: https://artifacts.apis.io/noteboxd-com/authentication/noteboxd-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fragrance
- Data
- Perfume
---
