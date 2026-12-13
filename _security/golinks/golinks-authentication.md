---
anonymous_access: false
api_key_in: []
api_specs:
- filename: golinks-openapi-generated.yml
  format: yaml
  label: GoLinks API
  slug: golinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/golinks/openapi/_ae-authored/golinks-openapi-generated.yml
auth_types: []
description: Authentication
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: GoLinks Authentication
name_suffix: Authentication
oauth_flows: []
overview: GoLinks declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: GoLinks
provider_slug: golinks
scheme_count: 2
schemes:
- evidence: 'Requests are authenticated with HTTP Bearer authentication . Provide the token in the Authorization header: Authorization : Bearer {ACCESS_TOKEN}'
  header: Authorization
  how_to_obtain: Sign in to GoLinks, open Developer Tools › API and click Create token.
  location: header
  name: API token
  type: http-bearer
- authorize_url: https://www.golinks.io/oauth_authorize.php
  evidence: 'Registered apps use the Authorization Code flow with PKCE . Apps are public clients: there is no client secret, the code_verifier proves possession of the authorization code instead.'
  header: Authorization
  how_to_obtain: Workspace admins can register apps in Developer Tools › OAuth Apps, then use the Authorization Code flow with PKCE to obtain an access token.
  location: header
  name: OAuth 2.0
  scopes:
  - golinks:read
  - golinks:write
  - search:read
  - users:read
  - admin:read
  token_url: /oauth/token
  type: oauth2
slug: golinks-authentication
source_filename: golinks-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.golinks.io/
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.golinks.io/\nsources:\n- https://docs.golinks.io/\ndescription: Authentication\nschemes:\n- type: http-bearer\n  name: API token\n  evidence: 'Requests are authenticated with HTTP Bearer authentication . Provide the token in the Authorization header: Authorization : Bearer\n    {ACCESS_TOKEN}'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign in to GoLinks, open Developer Tools › API and click Create token.\n- type: oauth2\n  name: OAuth 2.0\n  evidence: 'Registered apps use the Authorization Code flow with PKCE . Apps are public clients: there is no client secret, the code_verifier\n    proves possession of the authorization code instead.'\n  location: header\n  header: Authorization\n  token_url: /oauth/token\n  authorize_url: https://www.golinks.io/oauth_authorize.php\n  scopes:\n  - golinks:read\n  - golinks:write\n  - search:read\n  - users:read\n\
  \  - admin:read\n  how_to_obtain: Workspace admins can register apps in Developer Tools › OAuth Apps, then use the Authorization Code flow with PKCE to obtain\n    an access token.\nnote: No other authentication schemes are documented.\ndocs: https://docs.golinks.io/\n"
source_yaml_url: https://artifacts.apis.io/golinks/authentication/golinks-authentication.yml
summary_line: 2 schemes
tags:
- Company
- URL Shorteners
- Knowledge Management
- Enterprise
- Artificial Intelligence
---
