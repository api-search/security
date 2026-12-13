---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Spherity Authentication
name_suffix: Authentication
oauth_flows: []
overview: Spherity declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Spherity
provider_slug: spherity
scheme_count: 1
schemes:
- credentials_source: Client ID, client secret and audience are shown in the Settings section of your CARO instance
  flow: clientCredentials
  header: 'Authorization: Bearer {token}'
  limits: In the absence of any further agreement with us, each client is limited to 150 tokens per 24 hour window.
  token_lifetime: '24 h (expires_in: 86400)'
  token_request: 'JSON body: audience, grant_type=client_credentials, client_id, client_secret'
  token_type: Bearer (JWT)
  token_url: https://auth.caro.vc/oauth/token
  type: oauth2
slug: spherity-authentication
source_filename: spherity-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: searched\nsource: https://caro-learn-boston.pages.dev/authentication\ndocs: https://caro-learn-boston.pages.dev/authentication\napi: CARO API (https://api.caro.vc/api/v1)\nschemes:\n- type: oauth2\n  flow: clientCredentials\n  token_url: https://auth.caro.vc/oauth/token\n  token_request: 'JSON body: audience, grant_type=client_credentials, client_id, client_secret'\n  token_type: Bearer (JWT)\n  token_lifetime: '24 h (expires_in: 86400)'\n  credentials_source: Client ID, client secret and audience are shown in the Settings section of your CARO instance\n  header: 'Authorization: Bearer {token}'\n  limits: In the absence of any further agreement with us, each client is limited to 150 tokens per 24 hour window.\nnote: The docs publish no OAuth scopes. This module did not call the token endpoint. It is recorded from the docs only.\n"
source_yaml_url: https://artifacts.apis.io/spherity/authentication/spherity-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Digital Identity
- Decentralized Identity
- Verifiable Credentials
- Compliance
- DSCSA
- Digital Product Passport
- Supply Chain
- Pharmaceuticals
---
