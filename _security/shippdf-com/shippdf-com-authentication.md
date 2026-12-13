---
anonymous_access: false
api_key_in: []
api_specs:
- filename: shippdf-com-openapi-generated.yml
  format: yaml
  label: ShipPDF API
  slug: shippdf-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shippdf-com/openapi/_ae-authored/shippdf-com-openapi-generated.yml
auth_types: []
description: Authentication methods for ShipPDF REST API and MCP
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ShipPDF Authentication
name_suffix: Authentication
oauth_flows: []
overview: ShipPDF declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ShipPDF
provider_slug: shippdf-com
scheme_count: 2
schemes:
- evidence: Every ShipPDF REST API request needs a workspace API token. Send it in the Authorization header to access the projects, templates, and documents allowed by its scopes.
  header: Authorization
  how_to_obtain: Create a key in the ShipPDF workspace under Members & keys, then copy the generated token.
  location: header
  name: Workspace API token
  type: http-bearer
- evidence: ShipPDF supports authorization code flow with PKCE ( S256 ), Client ID Metadata Documents, and dynamic client registration.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Add the remote server URL to your client and choose OAuth; the client discovers ShipPDF’s authorization server via the well‑known configuration at https://mcp.shippdf.com/.well-known/oauth-protected-resource.
  location: header
  name: ShipPDF MCP OAuth
  scopes:
  - templates:read
  - templates:write
  - documents:create
  - documents:read
  - projects:read
  type: oauth2
slug: shippdf-com-authentication
source_filename: shippdf-com-authentication.yml
source_heading: Authentication Profile
source_url: https://shippdf.com/docs/authentication/
source_yaml: "generated: '2026-11-24'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://shippdf.com/docs/authentication/\nsources:\n- https://shippdf.com/docs/authentication/\n- https://shippdf.com/docs/mcp/authentication/\n- https://shippdf.com/docs/api/#tag/identity/GET/v1/whoami\n- https://shippdf.com/docs/api/\ndescription: Authentication methods for ShipPDF REST API and MCP\nschemes:\n- type: http-bearer\n  name: Workspace API token\n  evidence: Every ShipPDF REST API request needs a workspace API token. Send it in the Authorization header to access the projects, templates,\n    and documents allowed by its scopes.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a key in the ShipPDF workspace under Members & keys, then copy the generated token.\n- type: oauth2\n  name: ShipPDF MCP OAuth\n  evidence: ShipPDF supports authorization code flow with PKCE ( S256 ), Client ID Metadata Documents, and dynamic client registration.\n  location:\
  \ header\n  header: Authorization\n  flows:\n  - authorization_code\n  scopes:\n  - templates:read\n  - templates:write\n  - documents:create\n  - documents:read\n  - projects:read\n  how_to_obtain: Add the remote server URL to your client and choose OAuth; the client discovers ShipPDF’s authorization server via the well‑known\n    configuration at https://mcp.shippdf.com/.well-known/oauth-protected-resource.\ndocs: https://shippdf.com/docs/authentication/\n"
source_yaml_url: https://artifacts.apis.io/shippdf-com/authentication/shippdf-com-authentication.yml
summary_line: 2 schemes
tags:
- Document Generation
- PDF Automation
- No‑code Integration
- Templates
- Labels
- Reporting
---
