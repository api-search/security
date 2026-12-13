---
anonymous_access: false
api_key_in: []
auth_types: []
description: 'Social Champ supports two authentication methods: API keys and OAuth access tokens. Both are sent as Bearer tokens in the Authorization header.'
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Social Champ Authentication
name_suffix: Authentication
oauth_flows: []
overview: Social Champ declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Social Champ
provider_slug: socialchamp-com
scheme_count: 2
schemes:
- evidence: 'Every REST request needs a token in its Authorization header: Authorization: Bearer YOUR_TOKEN'
  header: Authorization
  how_to_obtain: Create an API key in Settings → Developer → API Keys.
  location: header
  name: API key
  scopes:
  - read_profile
  - manage_post
  - manage_team
  type: http-bearer
- authorize_url: https://api.socialchamp.com/oauth2/authorize
  evidence: Your integration receives an access token and uses it to call the same REST API.
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Register an OAuth client, then follow the OAuth guide to obtain an authorization code and exchange it for an access token.
  location: header
  name: OAuth access token
  scopes:
  - read_profile
  - manage_post
  - manage_team
  type: http-bearer
slug: socialchamp-com-authentication
source_filename: socialchamp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.socialchamp.com/docs/authentication
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.socialchamp.com/docs/authentication\nsources:\n- https://developers.socialchamp.com/docs/authentication\n- https://developers.socialchamp.com/docs/oauth\n- https://developers.socialchamp.com/docs/create-api-token\n- https://help.socialchamp.com/knowledge-base/billing/change-login-credentials/\ndescription: 'Social Champ supports two authentication methods: API keys and OAuth access tokens. Both are sent as Bearer tokens in the Authorization\n  header.'\nschemes:\n- type: http-bearer\n  name: API key\n  evidence: 'Every REST request needs a token in its Authorization header: Authorization: Bearer YOUR_TOKEN'\n  location: header\n  header: Authorization\n  scopes:\n  - read_profile\n  - manage_post\n  - manage_team\n  how_to_obtain: Create an API key in Settings → Developer → API Keys.\n- type: http-bearer\n  name: OAuth access token\n  evidence: Your integration\
  \ receives an access token and uses it to call the same REST API.\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://api.socialchamp.com/oauth2/authorize\n  scopes:\n  - read_profile\n  - manage_post\n  - manage_team\n  how_to_obtain: Register an OAuth client, then follow the OAuth guide to obtain an authorization code and exchange it for an access token.\ndocs: https://developers.socialchamp.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/socialchamp-com/authentication/socialchamp-com-authentication.yml
summary_line: 2 schemes
tags:
- Social Media
- Software-as-a-Service
- Artificial Intelligence
- Marketing
- Agency Tools
---
