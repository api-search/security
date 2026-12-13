---
anonymous_access: false
api_key_in: []
auth_types: []
description: Vaybel MCP authentication uses Personal Access Tokens (PATs) which are long‑lived bearer tokens sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vaybel Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vaybel declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vaybel
provider_slug: vaybel-com
scheme_count: 1
schemes:
- evidence: 'Every MCP request carries one in the Authorization header: plaintext Authorization: Bearer vbl_pat_live_<32 urlsafe chars>'
  header: Authorization
  how_to_obtain: Create token via Dashboard → Settings → API & MCP → Create token; choose label and scopes.
  location: header
  name: Personal Access Token
  type: http-bearer
slug: vaybel-com-authentication
source_filename: vaybel-com-authentication.yml
source_heading: Authentication Profile
source_url: https://vaybel.com/docs/mcp/authentication
source_yaml: "generated: '2026-11-27'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://vaybel.com/docs/mcp/authentication\nsources:\n- https://vaybel.com/docs/mcp/authentication\n- https://vaybel.com/docs/getting-started/launch-your-first-product\n- https://vaybel.com/docs/getting-started/agent\n- https://vaybel.com/docs/getting-started/overview\ndescription: Vaybel MCP authentication uses Personal Access Tokens (PATs) which are long‑lived bearer tokens sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Personal Access Token\n  evidence: 'Every MCP request carries one in the Authorization header: plaintext Authorization: Bearer vbl_pat_live_<32 urlsafe chars>'\n  location: header\n  header: Authorization\n  how_to_obtain: Create token via Dashboard → Settings → API & MCP → Create token; choose label and scopes.\ndocs: https://vaybel.com/docs/mcp/authentication\n"
source_yaml_url: https://artifacts.apis.io/vaybel-com/authentication/vaybel-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Apparel
- Print on Demand
- E-Commerce
- Platform
---
