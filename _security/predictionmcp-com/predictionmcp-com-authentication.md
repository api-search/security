---
anonymous_access: false
api_key_in: []
api_specs:
- filename: predictionmcp-com-feedback-api-openapi.yml
  format: yaml
  label: Prediction MCP Feedback API
  slug: predictionmcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictionmcp-com/openapi/predictionmcp-com-feedback-api-openapi.yml
- filename: predictionmcp-com-google-news-api-openapi.yml
  format: yaml
  label: Prediction MCP Google News API
  slug: predictionmcp-com-google-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictionmcp-com/openapi/predictionmcp-com-google-news-api-openapi.yml
- filename: predictionmcp-com-prediction-api-openapi.yml
  format: yaml
  label: Prediction MCP Prediction API
  slug: predictionmcp-com-prediction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictionmcp-com/openapi/predictionmcp-com-prediction-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: Prediction MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Prediction MCP secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Prediction MCP
provider_slug: predictionmcp-com
scheme_count: 1
schemes:
- description: 'Get your free API key: https://predictionmcp.com/login. Send it as `Authorization: Bearer <key>`.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/predictionmcp-com-openapi.json
  type: http
slug: predictionmcp-com-authentication
source_filename: predictionmcp-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: derived\nsource: openapi/predictionmcp-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  description: 'Get your free API key: https://predictionmcp.com/login. Send it as `Authorization:\n    Bearer <key>`.'\n  sources:\n  - openapi/predictionmcp-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/predictionmcp-com/authentication/predictionmcp-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Prediction-Market
- AI Agents
- MCP Server
- Forecasting
---
