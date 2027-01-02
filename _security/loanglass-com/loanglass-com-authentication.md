---
anonymous_access: false
api_key_in: []
api_specs:
- filename: loanglass-com-checks-api-openapi.yml
  format: yaml
  label: LoanGlass Checks API
  slug: loanglass-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-checks-api-openapi.yml
- filename: loanglass-com-free-api-openapi.yml
  format: yaml
  label: LoanGlass Free API
  slug: loanglass-com-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-free-api-openapi.yml
- filename: loanglass-com-home-equity-api-openapi.yml
  format: yaml
  label: LoanGlass Home equity API
  slug: loanglass-com-home-equity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-home-equity-api-openapi.yml
- filename: loanglass-com-lenders-api-openapi.yml
  format: yaml
  label: LoanGlass Lenders API
  slug: loanglass-com-lenders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-lenders-api-openapi.yml
- filename: loanglass-com-rates-and-offers-api-openapi.yml
  format: yaml
  label: LoanGlass Rates and offers API
  slug: loanglass-com-rates-and-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loanglass-com/openapi/loanglass-com-rates-and-offers-api-openapi.yml
auth_types: []
description: LoanGlass API uses a simple API key passed as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: LoanGlass Authentication
name_suffix: Authentication
oauth_flows: []
overview: LoanGlass declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: LoanGlass
provider_slug: loanglass-com
scheme_count: 1
schemes:
- evidence: 'curl "https://api.loanglass.com/v1/offers?state=TX&home_price=500000&down_payment=100000&credit_score=740&limit=5" \ -H "Authorization: Bearer $LOANGLASS_API_KEY"'
  header: Authorization
  how_to_obtain: Create a LoanGlass account, generate an API key and use it as a Bearer token.
  location: header
  name: Bearer
  type: http-bearer
slug: loanglass-com-authentication
source_filename: loanglass-com-authentication.yml
source_heading: Authentication Profile
source_url: https://www.loanglass.com/login/?returnUrl=%2Fdevelopers%2Fkeys
source_yaml: "generated: '2026-12-23'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.loanglass.com/login/?returnUrl=%2Fdevelopers%2Fkeys\nsources:\n- https://www.loanglass.com/login/?returnUrl=%2Fdevelopers%2Fkeys\n- https://www.loanglass.com/developers/api\ndescription: LoanGlass API uses a simple API key passed as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl \"https://api.loanglass.com/v1/offers?state=TX&home_price=500000&down_payment=100000&credit_score=740&limit=5\" \\ -H \"Authorization:\n    Bearer $LOANGLASS_API_KEY\"'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a LoanGlass account, generate an API key and use it as a Bearer token.\ndocs: https://www.loanglass.com/login/?returnUrl=%2Fdevelopers%2Fkeys\n"
source_yaml_url: https://artifacts.apis.io/loanglass-com/authentication/loanglass-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Mortgage
- Finance
- Rates
- Real-Time
---
