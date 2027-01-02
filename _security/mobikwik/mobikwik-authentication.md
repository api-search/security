---
anonymous_access: false
api_key_in: []
api_specs:
- filename: mobikwik-checkstatus-api-openapi.yml
  format: yaml
  label: Mobikwik Checkstatus API
  slug: mobikwik-checkstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-checkstatus-api-openapi.yml
- filename: mobikwik-createwalletuser-api-openapi.yml
  format: yaml
  label: Mobikwik Createwalletuser API
  slug: mobikwik-createwalletuser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-createwalletuser-api-openapi.yml
- filename: mobikwik-https-api-openapi.yml
  format: yaml
  label: 'Mobikwik Https: API'
  slug: mobikwik-https-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-https-api-openapi.yml
- filename: mobikwik-otpgenerate-api-openapi.yml
  format: yaml
  label: Mobikwik Otpgenerate API
  slug: mobikwik-otpgenerate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-otpgenerate-api-openapi.yml
- filename: mobikwik-querywallet-api-openapi.yml
  format: yaml
  label: Mobikwik Querywallet API
  slug: mobikwik-querywallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-querywallet-api-openapi.yml
- filename: mobikwik-refundcheckstatus-api-openapi.yml
  format: yaml
  label: Mobikwik Refundcheckstatus API
  slug: mobikwik-refundcheckstatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-refundcheckstatus-api-openapi.yml
- filename: mobikwik-tokengenerate-api-openapi.yml
  format: yaml
  label: Mobikwik Tokengenerate API
  slug: mobikwik-tokengenerate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-tokengenerate-api-openapi.yml
- filename: mobikwik-tokenregenerate-api-openapi.yml
  format: yaml
  label: Mobikwik Tokenregenerate API
  slug: mobikwik-tokenregenerate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-tokenregenerate-api-openapi.yml
- filename: mobikwik-userbalance-api-openapi.yml
  format: yaml
  label: Mobikwik Userbalance API
  slug: mobikwik-userbalance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-userbalance-api-openapi.yml
- filename: mobikwik-wallet-api-openapi.yml
  format: yaml
  label: Mobikwik Wallet API
  slug: mobikwik-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-wallet-api-openapi.yml
- filename: mobikwik-walletapis-api-openapi.yml
  format: yaml
  label: Mobikwik Walletapis API
  slug: mobikwik-walletapis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mobikwik/openapi/mobikwik-walletapis-api-openapi.yml
auth_types: []
description: Authentication is performed by sending a checksum generated with HMAC SHA256 using the merchant's secret key as a query parameter.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Mobikwik Authentication
name_suffix: Authentication
oauth_flows: []
overview: Mobikwik declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Mobikwik
provider_slug: mobikwik
scheme_count: 1
schemes:
- evidence: Checksum algorithm used is  **HMAC SHA256** and for the given merchant "MBK9006" secret key is  **ju6tygh7u7tdg554k098ujd5468o**.
  how_to_obtain: Merchant obtains the secret key from MobiKwik and computes the HMAC SHA256 checksum over the required fields.
  location: query
  name: checksum
  type: apiKey
slug: mobikwik-authentication
source_filename: mobikwik-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.mobikwik.com/reference/token-generate.md
source_yaml: "generated: '2026-12-16'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developers.mobikwik.com/reference/token-generate.md\nsources:\n- https://developers.mobikwik.com/reference/token-generate.md\n- https://developers.mobikwik.com/reference/token-regenerate.md\n- https://developers.mobikwik.com/reference/token-expire-api.md\n- https://developers.mobikwik.com/reference/token-generate\ndescription: Authentication is performed by sending a checksum generated with HMAC SHA256 using the merchant's secret key as a query parameter.\nschemes:\n- type: apiKey\n  name: checksum\n  evidence: Checksum algorithm used is  **HMAC SHA256** and for the given merchant \"MBK9006\" secret key is  **ju6tygh7u7tdg554k098ujd5468o**.\n  location: query\n  how_to_obtain: Merchant obtains the secret key from MobiKwik and computes the HMAC SHA256 checksum over the required fields.\ndocs: https://developers.mobikwik.com/reference/token-generate.md\n"
source_yaml_url: https://artifacts.apis.io/mobikwik/authentication/mobikwik-authentication.yml
summary_line: 1 scheme
tags:
- Fintech
- Digital Wallet
- Payments
- India
- Mobile Recharge
---
