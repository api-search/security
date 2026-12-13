---
anonymous_access: false
api_key_in: []
api_specs:
- filename: iprally-openapi-generated.yml
  format: yaml
  label: Iprally API
  slug: iprally-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iprally/openapi/_ae-authored/iprally-openapi-generated.yml
auth_types: []
description: Authentication uses Auth0 with OAuth 2.1 and PKCE.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Iprally Authentication
name_suffix: Authentication
oauth_flows: []
overview: Iprally declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Iprally
provider_slug: iprally
scheme_count: 1
schemes:
- evidence: Your application will open a browser window where you sign in with your IPRally account. The connection is secured with OAuth 2.1 and PKCE, handled automatically by your application.
  flows:
  - authorization_code
  how_to_obtain: User signs in via a browser window; the OAuth flow with PKCE is performed automatically.
  name: Auth0 OAuth 2.1 PKCE
  type: oauth2
slug: iprally-authentication
source_filename: iprally-authentication.yml
source_heading: Authentication Profile
source_url: https://help.iprally.com/en/articles/10044908-adaptive-multi-factor-authentication.md
source_yaml: "generated: '2026-12-04'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.iprally.com/en/articles/10044908-adaptive-multi-factor-authentication.md\nsources:\n- https://help.iprally.com/en/articles/10044908-adaptive-multi-factor-authentication.md\n- https://help.iprally.com/en/articles/16034656-setup-for-personal-accounts.md\n- https://help.iprally.com/en/articles/16034673-setup-for-enterprise-it-managed-environments.md\n- https://help.iprally.com/en/articles/16034767-mcp-setup-and-administration.md\ndescription: Authentication uses Auth0 with OAuth 2.1 and PKCE.\nschemes:\n- type: oauth2\n  name: Auth0 OAuth 2.1 PKCE\n  evidence: Your application will open a browser window where you sign in with your IPRally account. The connection is secured with OAuth 2.1\n    and PKCE, handled automatically by your application.\n  flows:\n  - authorization_code\n  how_to_obtain: User signs in via a browser window; the OAuth flow with PKCE is performed\
  \ automatically.\ndocs: https://help.iprally.com/en/articles/10044908-adaptive-multi-factor-authentication.md\n"
source_yaml_url: https://artifacts.apis.io/iprally/authentication/iprally-authentication.yml
summary_line: 1 scheme
tags:
- Patents
- Search
- Intelligence
- Law
- Artificial Intelligence
---
