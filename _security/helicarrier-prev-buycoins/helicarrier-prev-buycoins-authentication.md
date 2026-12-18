---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Helicarrier (prev Buycoins) Authentication
name_suffix: Authentication
oauth_flows: []
overview: Helicarrier (prev Buycoins) declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Helicarrier (prev Buycoins)
provider_slug: helicarrier-prev-buycoins
scheme_count: 1
schemes:
- credentials:
  - Public Key
  - Secret Key
  description: HTTP Basic authentication with the Public Key as username and the Secret Key as password, both generated on the API Settings screen of the BuyCoins app. The secret key is displayed once and never stored by BuyCoins.
  env_vars_in_docs_example:
  - BUYCOINS_PUBLIC_KEY
  - BUYCOINS_SECRET_KEY
  header: Authorization
  in: header
  name: basicAuth
  scheme: basic
  type: http
slug: helicarrier-prev-buycoins-authentication
source_filename: helicarrier-prev-buycoins-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: http://web.archive.org/web/20220704024319/https://developers.buycoins.africa/introduction/authentication\ndocs: http://web.archive.org/web/20220704024319/https://developers.buycoins.africa/introduction/authentication\nnote: Read from the Wayback Machine copy of the BuyCoins API Guide; developers.buycoins.africa now returns 403 and the GraphQL endpoint https://backend.buycoins.tech/api/graphql does not answer (2026-12-16).\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  in: header\n  header: Authorization\n  description: HTTP Basic authentication with the Public Key as username and the Secret Key as password, both generated on the API Settings screen of the BuyCoins app. The secret key is displayed once and never stored by BuyCoins.\n  credentials:\n  - Public Key\n  - Secret Key\n  env_vars_in_docs_example:\n  - BUYCOINS_PUBLIC_KEY\n  - BUYCOINS_SECRET_KEY\nwebhook_verification:\n  header: X-Webhook-Signature\n\
  \  algorithm: HMAC SHA1 of the request body, signed with the Webhook Token\n  source: http://web.archive.org/web/20220704015934/https://developers.buycoins.africa/webhooks/verification\n"
source_yaml_url: https://artifacts.apis.io/helicarrier-prev-buycoins/authentication/helicarrier-prev-buycoins-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Cryptocurrency
- Fintech
- Payments
- Remittances
- Africa
- Web3
---
