---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vortexa Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vortexa declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vortexa
provider_slug: vortexa
scheme_count: 1
schemes:
- description: Customer API key. The official SDK appends it as the `apikey` query parameter on every request to https://api.vortexa.com (vortexasdk/client.py builds `{API_URL}{path}?_sdk=python_v{version}&apikey={api_key}`).
  env_var: VORTEXA_API_KEY
  evidence: https://github.com/VorTECHsa/python-sdk/blob/master/vortexasdk/client.py
  failure: 'SDK maps HTTP 401 to: ''Check that your API key is correct and has not been revoked.'' (comment: A 401 means the API key is missing, invalid or revoked.)'
  in: query
  name: apikey
  obtain: To get an API key and experiment with Vortexa's data, you can request a demo here (https://www.vortexa.com/demo).
  type: apiKey
slug: vortexa-authentication
source_filename: vortexa-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/VorTECHsa/python-sdk/blob/master/README.md\ndocs: https://vortechsa.github.io/python-sdk/\nschemes:\n- type: apiKey\n  name: apikey\n  in: query\n  description: Customer API key. The official SDK appends it as the `apikey` query parameter on every request to https://api.vortexa.com (vortexasdk/client.py builds `{API_URL}{path}?_sdk=python_v{version}&apikey={api_key}`).\n  evidence: https://github.com/VorTECHsa/python-sdk/blob/master/vortexasdk/client.py\n  env_var: VORTEXA_API_KEY\n  obtain: \"To get an API key and experiment with Vortexa's data, you can request a demo here (https://www.vortexa.com/demo).\"\n  failure: \"SDK maps HTTP 401 to: 'Check that your API key is correct and has not been revoked.' (comment: A 401 means the API key is missing, invalid or revoked.)\"\nnote: The provider's API reference at docs.vortexa.com requires a customer login and was not read; the scheme above is taken from the\
  \ provider's own open-source SDK and README (\"Set your `VORTEXA_API_KEY` environment variable, that's all.\"). No OAuth is documented, so no scopes file.\n"
source_yaml_url: https://artifacts.apis.io/vortexa/authentication/vortexa-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Energy
- Commodities
- Shipping
- Freight
- Market Data
- Oil and Gas
- Analytics
---
