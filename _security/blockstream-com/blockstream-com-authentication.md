---
anonymous_access: false
api_key_in: []
api_specs:
- filename: blockstream-com-openapi-generated.yml
  format: yaml
  label: Blockstream API
  slug: blockstream-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockstream-com/openapi/_ae-authored/blockstream-com-openapi-generated.yml
auth_types: []
description: Authentication for Blockstream Explorer Enterprise API uses OAuth2 client‑credentials flow to obtain a Bearer token, which is then sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Blockstream Authentication
name_suffix: Authentication
oauth_flows: []
overview: Blockstream declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Blockstream
provider_slug: blockstream-com
scheme_count: 1
schemes:
- evidence: 'In order to make REST API requests to the Blockstream Explorer Enterprise endpoints, you first need to request an access token using your client_id and client_secret to this endpoint: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token'
  flows:
  - client_credentials
  how_to_obtain: Generate a client_id and client_secret pair in the Manage Keys page, then POST them to the token endpoint.
  name: OAuth2
  scopes:
  - openid
  token_url: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token
  type: oauth2
slug: blockstream-com-authentication
source_filename: blockstream-com-authentication.yml
source_heading: Authentication Profile
source_url: https://help.blockstream.com/blockstream-explorer-api/more/supported-libraries-for-explorer-enterprise-api-authentication
source_yaml: "generated: '2026-12-11'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://help.blockstream.com/blockstream-explorer-api/more/supported-libraries-for-explorer-enterprise-api-authentication\nsources:\n- https://help.blockstream.com/blockstream-explorer-api/more/supported-libraries-for-explorer-enterprise-api-authentication\n- https://help.blockstream.com/blockstream-explorer-api/set-up-explorer-api/create-and-manage-your-api-keys\n- https://help.blockstream.com/blockstream-explorer-api/use-explorer-api/make-a-rest-api-request-with-your-api-keys\n- https://help.blockstream.com/blockstream-jade/add-more-security-functionality/use-jade-as-a-2fa-authentication-device\ndescription: Authentication for Blockstream Explorer Enterprise API uses OAuth2 client‑credentials flow to obtain a Bearer token, which is then\n  sent in the Authorization header.\nschemes:\n- type: oauth2\n  name: OAuth2\n  evidence: 'In order to make REST API requests to the Blockstream\
  \ Explorer Enterprise endpoints, you first need to request an access token using\n    your client_id and client_secret to this endpoint: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token'\n  flows:\n  - client_credentials\n  token_url: https://login.blockstream.com/realms/blockstream-public/protocol/openid-connect/token\n  scopes:\n  - openid\n  how_to_obtain: Generate a client_id and client_secret pair in the Manage Keys page, then POST them to the token endpoint.\ndocs: https://help.blockstream.com/blockstream-explorer-api/more/supported-libraries-for-explorer-enterprise-api-authentication\nnote: 1 extracted row(s) were dropped because their quote was not on the page.\n"
source_yaml_url: https://artifacts.apis.io/blockstream-com/authentication/blockstream-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Bitcoin
- Blockchain
- Infrastructure
- Wallets
---
