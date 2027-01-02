---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Rio Authentication
name_suffix: Authentication
oauth_flows: []
overview: Rio declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Rio
provider_slug: rio
scheme_count: 1
schemes:
- in: unknown
  issued_by: Rio account dashboard
  name: Rio API key
  quote: production endpoints with API keys generated from your account dashboard
  type: apiKey
slug: rio-authentication
source_filename: rio-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.rio.trade/skill.md\ndocs: https://docs.rio.trade/skill.md\nnote: >-\n  The public description of authentication is the provider's own agent skill; the full API reference (and with it the\n  exact header name) now sits inside the logged-in Rio dashboard and was not read. The skill states API keys are\n  generated from the account dashboard and must not be committed to version control.\nschemes:\n- type: apiKey\n  name: Rio API key\n  issued_by: Rio account dashboard\n  in: unknown\n  quote: production endpoints with API keys generated from your account dashboard\nenvironments:\n- name: sandbox\n  base_url: https://app.sandbox.rio.trade\n"
source_yaml_url: https://artifacts.apis.io/rio/authentication/rio-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Stablecoins
- Foreign Exchange
- Payments
- Cross-Border Payments
- Latin America
- Fintech
- Cryptocurrency
---
