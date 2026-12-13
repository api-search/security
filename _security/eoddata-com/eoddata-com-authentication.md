---
anonymous_access: false
api_key_in: []
api_specs:
- filename: eoddata-com-openapi.yml
  format: yaml
  label: EODData API
  slug: eoddata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/eoddata-com/openapi/eoddata-com-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: EODData Authentication
name_suffix: Authentication
oauth_flows: []
overview: EODData declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: EODData
provider_slug: eoddata-com
scheme_count: 2
schemes:
- description: Every API request that you make needs to be authenticated by appending you apiKey to each request.
  example: https://api.eoddata.com/exchange/list?apiKey=[yourApiKey]
  in: query
  name: apiKey
  obtain: https://eoddata.com/myaccount/api.aspx
  type: apiKey
- api: EODData XML Web Service
  description: SOAP Login operation returns a token used by subsequent calls (per the WSDL); not exercised.
  evidence: https://ws.eoddata.com/data.asmx?WSDL
  type: username-password
slug: eoddata-com-authentication
source_filename: eoddata-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: EODData authentication\ngenerated: '2026-12-03'\nmethod: searched\nsource: https://eoddata.com/products/api.aspx\ndocs: https://eoddata.com/products/api.aspx\nschemes:\n- type: apiKey\n  in: query\n  name: apiKey\n  description: Every API request that you make needs to be authenticated by appending\n    you apiKey to each request.\n  example: https://api.eoddata.com/exchange/list?apiKey=[yourApiKey]\n  obtain: https://eoddata.com/myaccount/api.aspx\n- type: username-password\n  api: EODData XML Web Service\n  description: SOAP Login operation returns a token used by subsequent calls (per\n    the WSDL); not exercised.\n  evidence: https://ws.eoddata.com/data.asmx?WSDL\nnote: The OpenAPI contract declares no securitySchemes; the apiKey query parameter\n  is documented in info.description.\n"
source_yaml_url: https://artifacts.apis.io/eoddata-com/authentication/eoddata-com-authentication.yml
summary_line: 2 schemes
tags:
- Stock Data
- Historical Data
- Intraday Data
- Data Feed
- Market Data
- Fundamentals
- Technical Indicators
- SOAP
---
