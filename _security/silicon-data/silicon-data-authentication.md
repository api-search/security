---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for Silicon Data APIs
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Silicon Data Authentication
name_suffix: Authentication
oauth_flows: []
overview: Silicon Data declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Silicon Data
provider_slug: silicon-data
scheme_count: 2
schemes:
- evidence: Requests should include an Authorization header containing the word `Bearer` followed by the API Key.
  header: Authorization
  how_to_obtain: Download the credential file and retrieve the string key.
  location: header
  name: Bearer
  type: http-bearer
- evidence: '**🔒OAuth2**: OAuth2PasswordBearer'
  flows:
  - password
  name: OAuth2PasswordBearer
  token_url: token
  type: oauth2
slug: silicon-data-authentication
source_filename: silicon-data-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.silicondata.com/products/api-key.md
source_yaml: "generated: '2026-12-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.silicondata.com/products/api-key.md\nsources:\n- https://docs.silicondata.com/products/api-key.md\n- https://docs.silicondata.com/api-reference/token_index_api.md\n- https://docs.silicondata.com/products/token_pricebook.md\n- https://docs.silicondata.com/products/token_market_pulse.md\ndescription: Authentication methods for Silicon Data APIs\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Requests should include an Authorization header containing the word `Bearer` followed by the API Key.\n  location: header\n  header: Authorization\n  how_to_obtain: Download the credential file and retrieve the string key.\n- type: oauth2\n  name: OAuth2PasswordBearer\n  evidence: '**\U0001F512OAuth2**: OAuth2PasswordBearer'\n  flows:\n  - password\n  token_url: token\ndocs: https://docs.silicondata.com/products/api-key.md\n"
source_yaml_url: https://artifacts.apis.io/silicon-data/authentication/silicon-data-authentication.yml
summary_line: 2 schemes
tags:
- GPU pricing
- Compute market data
- Financial Institutions
- Data Center
- AI Infrastructure
- Benchmarking
---
