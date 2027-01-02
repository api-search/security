---
anonymous_access: false
api_key_in: []
api_specs:
- filename: a-x-ai-openapi-generated.yml
  format: yaml
  label: Athena XAI API
  slug: a-x-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a-x-ai/openapi/_ae-authored/a-x-ai-openapi-generated.yml
auth_types:
- http-bearer
- oauth2
description: Authentication methods for Athena XAI APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Athena XAI Authentication
name_suffix: Authentication
oauth_flows: []
overview: Athena XAI secures its APIs with http-bearer and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Athena XAI
provider_slug: a-x-ai
scheme_count: 2
schemes:
- evidence: 'Authorization: Bearer {{access-token}}'
  header: Authorization
  how_to_obtain: Generate a V3 API access token with your Client ID and Client Secret via the POST {{athena_url}}/oauth/token endpoint (client_credentials grant). The response contains an access_token which is sent as a Bearer token in the Authorization header.
  location: header
  name: API access token
  type: http-bearer
- evidence: Athena XAI authenticates APIs using the OAuth 2.0 standard. To generate access tokens from a Client ID and Client Secret, follow the OAuth2 flow.
  how_to_obtain: Obtain Client ID and Client Secret from the Athena XAI Admin dashboard (Profile section). Call POST {{athena_url}}/oauth/token with JSON body containing client_id, client_secret, grant_type "client_credentials", and scope "*" to receive an access_token.
  name: OAuth2 client_credentials
  scopes:
  - '*'
  token_url: '{{athena_url}}/oauth/token'
  type: oauth2
slug: a-x-ai-authentication
source_filename: a-x-ai-authentication.yml
source_heading: Authentication Profile
source_url: https://a-x.ai/documentation/authentication/
source_yaml: "generated: '2026-12-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://a-x.ai/documentation/authentication/\nsources:\n- https://a-x.ai/documentation/authentication/\n- https://a-x.ai/documentation/authentication/oauth2/\n- https://a-x.ai/rs/dokumentacija/authentication/\n- https://a-x.ai/rs/dokumentacija/authentication/oauth2/\ndescription: Authentication methods for Athena XAI APIs\nschemes:\n- type: http-bearer\n  name: API access token\n  evidence: 'Authorization: Bearer {{access-token}}'\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a V3 API access token with your Client ID and Client Secret via the POST {{athena_url}}/oauth/token endpoint (client_credentials\n    grant). The response contains an access_token which is sent as a Bearer token in the Authorization header.\n- type: oauth2\n  name: OAuth2 client_credentials\n  evidence: Athena XAI authenticates APIs using the OAuth 2.0 standard. To generate access\
  \ tokens from a Client ID and Client Secret, follow the\n    OAuth2 flow.\n  token_url: '{{athena_url}}/oauth/token'\n  scopes:\n  - '*'\n  how_to_obtain: Obtain Client ID and Client Secret from the Athena XAI Admin dashboard (Profile section). Call POST {{athena_url}}/oauth/token\n    with JSON body containing client_id, client_secret, grant_type \"client_credentials\", and scope \"*\" to receive an access_token.\ndocs: https://a-x.ai/documentation/authentication/\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/a-x-ai/authentication/a-x-ai-authentication.yml
summary_line: http-bearer/oauth2 · 2 schemes
tags:
- AI Search
- Visual Search
- Voice Search
- Shopping Assistant
- eCommerce
- Merchandising
- Integration
- Search
- Autocomplete
---
