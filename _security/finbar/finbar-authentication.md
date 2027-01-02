---
anonymous_access: false
api_key_in: []
api_specs:
- filename: finbar-openapi-generated.yml
  format: yaml
  label: Finbar API
  slug: finbar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finbar/openapi/_ae-authored/finbar-openapi-generated.yml
auth_types: []
description: Finbar uses OAuth authorization code with PKCE for applications that call the REST API.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Finbar Authentication
name_suffix: Authentication
oauth_flows: []
overview: Finbar declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Finbar
provider_slug: finbar
scheme_count: 1
schemes:
- evidence: Finbar uses OAuth authorization code with PKCE for applications that call the REST API.
  flows:
  - authorization_code
  how_to_obtain: Use the client ID and redirect URI registered for your app. If you're building a local script or native app, look for `registration_endpoint` in the authorization server metadata and send a POST request with a JSON body like the example to obtain a `client_id`. Then follow the PKCE‑enabled authorization code flow described on the page.
  name: OAuth
  scopes:
  - read
  - write
  type: oauth2
slug: finbar-authentication
source_filename: finbar-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.finbar.com/api-mcp/authentication.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.finbar.com/api-mcp/authentication.md\nsources:\n- https://docs.finbar.com/api-mcp/authentication.md\n- https://docs.finbar.com/api-mcp/api.md\ndescription: Finbar uses OAuth authorization code with PKCE for applications that call the REST API.\nschemes:\n- type: oauth2\n  name: OAuth\n  evidence: Finbar uses OAuth authorization code with PKCE for applications that call the REST API.\n  flows:\n  - authorization_code\n  scopes:\n  - read\n  - write\n  how_to_obtain: Use the client ID and redirect URI registered for your app. If you're building a local script or native app, look for `registration_endpoint`\n    in the authorization server metadata and send a POST request with a JSON body like the example to obtain a `client_id`. Then follow the PKCE‑enabled\n    authorization code flow described on the page.\ndocs: https://docs.finbar.com/api-mcp/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/finbar/authentication/finbar-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Finance
- Investment
- Analytics
---
