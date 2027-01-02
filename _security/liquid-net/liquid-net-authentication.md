---
anonymous_access: false
api_key_in: []
api_specs:
- filename: liquid-net-openapi-generated.yml
  format: yaml
  label: Liquid Network API
  slug: liquid-net-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/liquid-net/openapi/_ae-authored/liquid-net-openapi-generated.yml
auth_types: []
description: Authentication for Blockstream Explorer Enterprise API
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Liquid Network Authentication
name_suffix: Authentication
oauth_flows: []
overview: Liquid Network declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Liquid Network
provider_slug: liquid-net
scheme_count: 1
schemes:
- evidence: 'In order to make REST API requests to the Blockstream Explorer Enterprise endpoints, you first need to request an access token using your client_id and client_secret to this endpoint: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token'
  flows:
  - client_credentials
  how_to_obtain: Generate a new API key in the Manage Keys page to receive a client_id and client_secret pair.
  name: OAuth2 Client Credentials
  scopes:
  - openid
  - token-portal
  - email
  token_url: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token
  type: oauth2
slug: liquid-net-authentication
source_filename: liquid-net-authentication.yml
source_heading: Authentication Profile
source_url: https://help.blockstream.com/blockstream-explorer-api/more/supported-libraries-for-explorer-enterprise-api-authentication
source_yaml: "generated: '2026-12-14'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.blockstream.com/blockstream-explorer-api/more/supported-libraries-for-explorer-enterprise-api-authentication\nsources:\n- https://help.blockstream.com/blockstream-explorer-api/more/supported-libraries-for-explorer-enterprise-api-authentication\n- https://help.blockstream.com/blockstream-explorer-api/set-up-explorer-api/create-and-manage-your-api-keys\n- https://help.blockstream.com/blockstream-explorer-api/use-explorer-api/make-a-rest-api-request-with-your-api-keys\n- https://help.blockstream.com/blockstream-jade/add-more-security-functionality/use-jade-as-a-2fa-authentication-device\ndescription: Authentication for Blockstream Explorer Enterprise API\nschemes:\n- type: oauth2\n  name: OAuth2 Client Credentials\n  evidence: 'In order to make REST API requests to the Blockstream Explorer Enterprise endpoints, you first need to request an access token using\n    your\
  \ client_id and client_secret to this endpoint: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token'\n  flows:\n  - client_credentials\n  token_url: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token\n  scopes:\n  - openid\n  - token-portal\n  - email\n  how_to_obtain: Generate a new API key in the Manage Keys page to receive a client_id and client_secret pair.\ndocs: https://help.blockstream.com/blockstream-explorer-api/more/supported-libraries-for-explorer-enterprise-api-authentication\n"
source_yaml_url: https://artifacts.apis.io/liquid-net/authentication/liquid-net-authentication.yml
summary_line: 1 scheme
tags:
- Bitcoin
- Capital Markets
- Infrastructure
- Developers
- Merchants
---
