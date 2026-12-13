---
anonymous_access: false
api_key_in: []
auth_types: []
description: Pinata uses HTTP Bearer authentication (JWT) sent in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Pinata Authentication
name_suffix: Authentication
oauth_flows: []
overview: Pinata declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Pinata
provider_slug: go-pinata
scheme_count: 1
schemes:
- evidence: 'curl --request GET \     --url https://api.pinata.cloud/data/testAuthentication \     --header ''accept: application/json'' \     --header ''authorization: Bearer YOUR_PINATA_JWT'''
  header: Authorization
  how_to_obtain: Create an API key in the Pinata dashboard; the response includes a JWT that can be used as the bearer token.
  location: header
  name: bearerAuth
  type: http-bearer
slug: go-pinata-authentication
source_filename: go-pinata-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.pinata.cloud/account-management/api-keys.md
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.pinata.cloud/account-management/api-keys.md\nsources:\n- https://docs.pinata.cloud/account-management/api-keys.md\n- https://docs.pinata.cloud/api-reference/endpoint/v3-create-api-key.md\n- https://docs.pinata.cloud/api-reference/endpoint/v3-list-api-keys.md\n- https://docs.pinata.cloud/api-reference/endpoint/v3-revoke-api-key.md\ndescription: Pinata uses HTTP Bearer authentication (JWT) sent in the Authorization header.\nschemes:\n- type: http-bearer\n  name: bearerAuth\n  evidence: 'curl --request GET \\     --url https://api.pinata.cloud/data/testAuthentication \\     --header ''accept: application/json'' \\     --header\n    ''authorization: Bearer YOUR_PINATA_JWT'''\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the Pinata dashboard; the response includes a JWT that can be used as the bearer token.\ndocs: https://docs.pinata.cloud/account-management/api-keys.md\n"
source_yaml_url: https://artifacts.apis.io/go-pinata/authentication/go-pinata-authentication.yml
summary_line: 1 scheme
tags:
- IPFS
- Decentralized Storage
- File Uploads
- Developer Tools
- Private IPFS
---
