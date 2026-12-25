---
anonymous_access: false
api_key_in: []
api_specs:
- filename: utorg-openapi-generated.yml
  format: yaml
  label: UTORG Merchant API
  slug: merchant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/utorg/openapi/_ae-authored/utorg-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: UTORG Authentication
name_suffix: Authentication
oauth_flows: []
overview: UTORG declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: UTORG
provider_slug: utorg
scheme_count: 1
schemes:
- docs_label: Basic
  headers:
  - description: Authorization SID value; "will be provided by utPay support"
    name: X-AUTH-SID
  - description: Authorization nonce value; "should be random string for each request"
    name: X-AUTH-NONCE
  in: header
  name: X-AUTH-SID / X-AUTH-NONCE
  note: The docs title this scheme "Basic" but it is not HTTP Basic (RFC 7617); it is a support-issued static SID header plus a per-request random nonce header. No request signing, OAuth or self-serve key issuance is documented.
  type: apiKey
slug: utorg-authentication
source_filename: utorg-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.utpay.io/\ndocs: https://docs.utpay.io/\nname: UTORG authentication\nschemes:\n- name: X-AUTH-SID / X-AUTH-NONCE\n  type: apiKey\n  in: header\n  headers:\n  - name: X-AUTH-SID\n    description: Authorization SID value; \"will be provided by utPay support\"\n  - name: X-AUTH-NONCE\n    description: Authorization nonce value; \"should be random string for each request\"\n  docs_label: Basic\n  note: The docs title this scheme \"Basic\" but it is not HTTP Basic (RFC 7617); it is a support-issued static SID header plus a per-request random nonce header. No request signing, OAuth or self-serve key issuance is documented.\nwebhook_verification:\n  header: X-SIGN\n  algorithm: RSA-SHA256\n  encoding: base64\n  description: Postbacks can be verified with a public key requested from utPay support; the signature in X-SIGN covers the raw body.\nip_allowlisting:\n  sandbox: ['95.217.104.219']\n  production: ['34.90.55.199',\
  \ '34.91.26.119', '34.141.142.236']\noauth2: false\nnote: The generated OpenAPI (openapi/_ae-authored/utorg-openapi-generated.yml) declares no securitySchemes; this profile comes from the docs page.\n"
source_yaml_url: https://artifacts.apis.io/utorg/authentication/utorg-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Fintech
- Payments
- Stablecoins
- Crypto On-Ramp
- Wallets
---
