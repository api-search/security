---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Gotrade Authentication
name_suffix: Authentication
oauth_flows: []
overview: Gotrade declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Gotrade
provider_slug: gotrade
scheme_count: 1
schemes:
- description: 'Account holders create an API Key that lets their own software or an AI tool trade on their Gotrade account. Per the disclosure: "Every order sent with your API Key is executed as we receive it", "Your API Key is as powerful as your password. Anyone who gets it can trade on your Account until you revoke it."'
  header_name: null
  in: null
  name: API Key
  note: The transport (header name, query parameter or prefix), scopes and key format are not published; no public API reference exists.
  revocable: true
  type: apiKey
slug: gotrade-authentication
source_filename: gotrade-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://www.heygotrade.com/legal/gotrade-api-access-risk-disclosure.pdf\ndocs: https://www.heygotrade.com/legal/gotrade-api-access-risk-disclosure.pdf\nschemes:\n- name: API Key\n  type: apiKey\n  description: 'Account holders create an API Key that lets their own software or an AI tool trade on their Gotrade account. Per the disclosure: \"Every order sent with your API Key is executed as we receive it\", \"Your API Key is as powerful as your password. Anyone who gets it can trade on your Account until you revoke it.\"'\n  revocable: true\n  in: null\n  header_name: null\n  note: The transport (header name, query parameter or prefix), scopes and key format are not published; no public API reference exists.\nnote: Only the existence of a revocable, full-trading-power API Key is documented. No OAuth, scopes, read-only key mode or IP allow-listing is described.\n"
source_yaml_url: https://artifacts.apis.io/gotrade/authentication/gotrade-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Brokerage
- Fintech
- Investing
- Stock Trading
- Fractional Shares
- US Stocks
---
