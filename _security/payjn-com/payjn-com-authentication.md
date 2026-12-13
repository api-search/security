---
anonymous_access: false
api_key_in: []
api_specs:
- filename: payjn-com-account-api-openapi.yml
  format: yaml
  label: PAYJN Account API
  slug: payjn-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjn-com/openapi/payjn-com-account-api-openapi.yml
- filename: payjn-com-collections-api-openapi.yml
  format: yaml
  label: PAYJN Collections API
  slug: payjn-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjn-com/openapi/payjn-com-collections-api-openapi.yml
- filename: payjn-com-payouts-api-openapi.yml
  format: yaml
  label: PAYJN Payouts API
  slug: payjn-com-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjn-com/openapi/payjn-com-payouts-api-openapi.yml
auth_types: []
description: Every PAYJN API request is signed with your RSA private key. The signature is sent in the `sign` header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: PAYJN Authentication
name_suffix: Authentication
oauth_flows: []
overview: PAYJN declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PAYJN
provider_slug: payjn-com
scheme_count: 1
schemes:
- evidence: Every PAYJN API request is signed with your RSA private key, and every notification from PAYJN is signed with PAYJN's private key. You verify notifications with PAYJN's public key.
  header: sign
  how_to_obtain: Generate an RSA key pair on your own server, upload the public key in the merchant dashboard, and keep the private key on your server.
  location: header
  name: RSA request signing
  type: other
slug: payjn-com-authentication
source_filename: payjn-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.payjn.com/authentication/
source_yaml: "generated: '2026-12-02'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.payjn.com/authentication/\nsources:\n- https://docs.payjn.com/authentication/\ndescription: Every PAYJN API request is signed with your RSA private key. The signature is sent in the `sign` header.\nschemes:\n- type: other\n  name: RSA request signing\n  evidence: Every PAYJN API request is signed with your RSA private key, and every notification from PAYJN is signed with PAYJN's private key.\n    You verify notifications with PAYJN's public key.\n  location: header\n  header: sign\n  how_to_obtain: Generate an RSA key pair on your own server, upload the public key in the merchant dashboard, and keep the private key on your\n    server.\ndocs: https://docs.payjn.com/authentication/\n"
source_yaml_url: https://artifacts.apis.io/payjn-com/authentication/payjn-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Payments
- Asia
- Fintech
---
