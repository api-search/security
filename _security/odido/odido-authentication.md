---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Odido Authentication
name_suffix: Authentication
oauth_flows: []
overview: Odido declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Odido
provider_slug: odido
scheme_count: 1
schemes:
- evidence: All Odido APIs use OAuth2 Client Credentials flow.
  flows:
  - client_credentials
  how_to_obtain: Create an application in the Developer Portal; a Client ID and Client Secret are generated automatically.
  name: OAuth2 Client Credentials
  token_url: https://connect.odido.nl/realms/tyk-dev-portal/protocol/openid-connect/token
  type: oauth2
slug: odido-authentication
source_filename: odido-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.odido.nl/auth/password/login
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.odido.nl/auth/password/login\nsources:\n- https://developer.odido.nl/auth/password/login\n- https://developer.odido.nl/get-started\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: All Odido APIs use OAuth2 Client Credentials flow.\n  flows:\n  - client_credentials\n  token_url: https://connect.odido.nl/realms/tyk-dev-portal/protocol/openid-connect/token\n  how_to_obtain: Create an application in the Developer Portal; a Client ID and Client Secret are generated automatically.\ndocs: https://developer.odido.nl/auth/password/login\n"
source_yaml_url: https://artifacts.apis.io/odido/authentication/odido-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Telecommunications
- Mobile
- Internet
- TV
- Netherlands
---
