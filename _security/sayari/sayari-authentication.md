---
anonymous_access: false
api_key_in: []
api_specs:
- filename: sayari-openapi-generated.yml
  format: yaml
  label: Sayari API
  slug: sayari-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sayari/openapi/_ae-authored/sayari-openapi-generated.yml
auth_types: []
description: Authentication schemes for Sayari API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sayari Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sayari declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sayari
provider_slug: sayari
scheme_count: 2
schemes:
- evidence: The Sayari API uses OAuth 2.0 client credentials flow with JWT access tokens for authentication.
  flows:
  - client_credentials
  how_to_obtain: Use your client_id and client_secret in a POST request to the token endpoint to receive a Bearer access token.
  name: OAuth 2.0 Client Credentials
  token_url: https://api.sayari.com/oauth/token
  type: oauth2
- evidence: 'Include the access token in the `Authorization` header for all API requests:'
  header: Authorization
  how_to_obtain: Obtain the token via the OAuth 2.0 client credentials flow described above.
  location: header
  name: Bearer Token
  type: http-bearer
slug: sayari-authentication
source_filename: sayari-authentication.yml
source_heading: Authentication Profile
source_url: https://documentation.sayari.com/api/key-concepts/introduction.md
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://documentation.sayari.com/api/key-concepts/introduction.md\nsources:\n- https://documentation.sayari.com/api/key-concepts/introduction.md\n- https://documentation.sayari.com/api/key-concepts/endpoint-overview.md\n- https://documentation.sayari.com/api/key-concepts/authentication.md\n- https://documentation.sayari.com/api/key-concepts/requests.md\ndescription: Authentication schemes for Sayari API\nschemes:\n- type: oauth2\n  name: OAuth 2.0 Client Credentials\n  evidence: The Sayari API uses OAuth 2.0 client credentials flow with JWT access tokens for authentication.\n  flows:\n  - client_credentials\n  token_url: https://api.sayari.com/oauth/token\n  how_to_obtain: Use your client_id and client_secret in a POST request to the token endpoint to receive a Bearer access token.\n- type: http-bearer\n  name: Bearer Token\n  evidence: 'Include the access token in the `Authorization`\
  \ header for all API requests:'\n  location: header\n  header: Authorization\n  how_to_obtain: Obtain the token via the OAuth 2.0 client credentials flow described above.\ndocs: https://documentation.sayari.com/api/key-concepts/introduction.md\n"
source_yaml_url: https://artifacts.apis.io/sayari/authentication/sayari-authentication.yml
summary_line: 2 schemes
tags:
- Risk Intelligence
- Compliance
- Sanctions Screening
- Beneficial Ownership
- Trade Compliance
- Economic Security
- Artificial Intelligence
- Third-Party Risk Management
---
