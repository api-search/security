---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tgpaycrypto-com-app-api-openapi.yml
  format: yaml
  label: TgPay Crypto App API
  slug: tgpaycrypto-com-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-app-api-openapi.yml
- filename: tgpaycrypto-com-checks-api-openapi.yml
  format: yaml
  label: TgPay Crypto Checks API
  slug: tgpaycrypto-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-checks-api-openapi.yml
- filename: tgpaycrypto-com-exchange-api-openapi.yml
  format: yaml
  label: TgPay Crypto Exchange API
  slug: tgpaycrypto-com-exchange-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-exchange-api-openapi.yml
- filename: tgpaycrypto-com-invoices-api-openapi.yml
  format: yaml
  label: TgPay Crypto Invoices API
  slug: tgpaycrypto-com-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-invoices-api-openapi.yml
- filename: tgpaycrypto-com-subscriptions-api-openapi.yml
  format: yaml
  label: TgPay Crypto Subscriptions API
  slug: tgpaycrypto-com-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-subscriptions-api-openapi.yml
- filename: tgpaycrypto-com-transfers-api-openapi.yml
  format: yaml
  label: TgPay Crypto Transfers API
  slug: tgpaycrypto-com-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-transfers-api-openapi.yml
- filename: tgpaycrypto-com-withdrawal-links-api-openapi.yml
  format: yaml
  label: TgPay Crypto Withdrawal Links API
  slug: tgpaycrypto-com-withdrawal-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-withdrawal-links-api-openapi.yml
- filename: tgpaycrypto-com-withdrawals-api-openapi.yml
  format: yaml
  label: TgPay Crypto Withdrawals API
  slug: tgpaycrypto-com-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgpaycrypto-com/openapi/tgpaycrypto-com-withdrawals-api-openapi.yml
auth_types: []
description: Authentication uses an API token provided in the TgPayCrypto-API-Token header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TgPay Crypto Authentication
name_suffix: Authentication
oauth_flows: []
overview: TgPay Crypto declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TgPay Crypto
provider_slug: tgpaycrypto-com
scheme_count: 1
schemes:
- evidence: Send your first request with the token in the TgPayCrypto-API-Token header.
  header: TgPayCrypto-API-Token
  how_to_obtain: Create an app in the Mini App, copy its API token when it is shown (once only).
  location: header
  name: TgPayCrypto-API-Token
  type: apiKey
slug: tgpaycrypto-com-authentication
source_filename: tgpaycrypto-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.tgpaycrypto.com/getting-started-as-a-developer/
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.tgpaycrypto.com/getting-started-as-a-developer/\nsources:\n- https://docs.tgpaycrypto.com/getting-started-as-a-developer/\n- https://docs.tgpaycrypto.com/ru/getting-started-as-a-developer/\n- https://docs.tgpaycrypto.com/de/getting-started-as-a-developer/\n- https://docs.tgpaycrypto.com/pt/getting-started-as-a-developer/\ndescription: Authentication uses an API token provided in the TgPayCrypto-API-Token header.\nschemes:\n- type: apiKey\n  name: TgPayCrypto-API-Token\n  evidence: Send your first request with the token in the TgPayCrypto-API-Token header.\n  location: header\n  header: TgPayCrypto-API-Token\n  how_to_obtain: Create an app in the Mini App, copy its API token when it is shown (once only).\nnote: No OAuth2, HTTP Bearer, or other authentication schemes are documented on the referenced pages.\ndocs: https://docs.tgpaycrypto.com/getting-started-as-a-developer/\n"
source_yaml_url: https://artifacts.apis.io/tgpaycrypto-com/authentication/tgpaycrypto-com-authentication.yml
summary_line: 1 scheme
tags:
- Cryptocurrency
- Wallets
- Telegram
- Payments
---
