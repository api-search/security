---
anonymous_access: false
api_key_in: []
api_specs:
- filename: minut-openapi-generated.yml
  format: yaml
  label: Minut API
  slug: minut-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/minut/openapi/_ae-authored/minut-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Minut Authentication
name_suffix: Authentication
oauth_flows: []
overview: Minut declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Minut
provider_slug: minut
scheme_count: 2
schemes:
- authorize_url: https://api.minut.com/v8/oauth/authorize
  evidence: Most endpoints in our API requires the user to be authenticated. For this we use OAuth2.
  flows:
  - authorization_code
  how_to_obtain: Configure an OAuth client in the Minut web app (Developer tools page) and use the standard OAuth2 authorization_code flow.
  name: OAuth2
  type: oauth2
- evidence: Most endpoints in our API requires the user to be authenticated. For this we use OAuth2.
  flows:
  - client_credentials
  how_to_obtain: Configure an OAuth client in the Minut web app (Developer tools page) and use the client_credentials grant to obtain an access token.
  name: OAuth2
  token_url: https://api.minut.com/v8/oauth/token
  type: oauth2
slug: minut-authentication
source_filename: minut-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.minut.com/authentication/partner/
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.minut.com/authentication/partner/\nsources:\n- https://developer.minut.com/authentication/partner/\n- https://developer.minut.com/authentication/user/\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: Most endpoints in our API requires the user to be authenticated. For this we use OAuth2.\n  flows:\n  - authorization_code\n  authorize_url: https://api.minut.com/v8/oauth/authorize\n  how_to_obtain: Configure an OAuth client in the Minut web app (Developer tools page) and use the standard OAuth2 authorization_code flow.\n- type: oauth2\n  name: OAuth2\n  evidence: Most endpoints in our API requires the user to be authenticated. For this we use OAuth2.\n  flows:\n  - client_credentials\n  token_url: https://api.minut.com/v8/oauth/token\n  how_to_obtain: Configure an OAuth client in the Minut web app (Developer tools page) and use the client_credentials grant\
  \ to obtain an access\n    token.\ndocs: https://developer.minut.com/authentication/partner/\n"
source_yaml_url: https://artifacts.apis.io/minut/authentication/minut-authentication.yml
summary_line: 2 schemes
tags:
- Property Management
- Smart Sensors
- Residential Buildings
- Guest Messaging
---
