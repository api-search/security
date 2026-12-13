---
anonymous_access: false
api_key_in: []
auth_types: []
description: OAuth2 authentication
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AIGeschikt Authentication
name_suffix: Authentication
oauth_flows: []
overview: AIGeschikt declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AIGeschikt
provider_slug: aigeschikt-nl
scheme_count: 1
schemes:
- authorize_url: https://qohqahjfigmatlwwawut.supabase.co/auth/v1/oauth/authorize
  evidence: '"grant_types_supported":["authorization_code","refresh_token"]'
  flows:
  - authorization_code
  - refresh_token
  how_to_obtain: client_secret_basic uses HTTP Basic Authorization header; client_secret_post uses request body; none requires no client secret.
  name: OAuth2
  scopes:
  - openid
  - profile
  - email
  - phone
  - offline_access
  type: oauth2
slug: aigeschikt-nl-authentication
source_filename: aigeschikt-nl-authentication.yml
source_heading: Authentication Profile
source_url: https://aigeschikt.nl/.well-known/oauth-protected-resource
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://aigeschikt.nl/.well-known/oauth-protected-resource\nsources:\n- https://aigeschikt.nl/.well-known/oauth-protected-resource\n- https://aigeschikt.nl/.well-known/oauth-authorization-server\ndescription: OAuth2 authentication\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: '\"grant_types_supported\":[\"authorization_code\",\"refresh_token\"]'\n  flows:\n  - authorization_code\n  - refresh_token\n  authorize_url: https://qohqahjfigmatlwwawut.supabase.co/auth/v1/oauth/authorize\n  scopes:\n  - openid\n  - profile\n  - email\n  - phone\n  - offline_access\n  how_to_obtain: client_secret_basic uses HTTP Basic Authorization header; client_secret_post uses request body; none requires no client secret.\ndocs: https://aigeschikt.nl/.well-known/oauth-protected-resource\n"
source_yaml_url: https://artifacts.apis.io/aigeschikt-nl/authentication/aigeschikt-nl-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Geo
- Artificial Intelligence
- Marketing
- Analytics
---
