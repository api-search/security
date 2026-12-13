---
anonymous_access: true
api_key_in: []
api_specs:
- filename: investboard-com-calculators-api-openapi.yml
  format: yaml
  label: Investboard Public Calculator API
  slug: calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investboard-com/openapi/investboard-com-calculators-api-openapi.yml
- filename: investboard-com-portfolio-analysis-api-openapi.yml
  format: yaml
  label: Investboard Public Portfolio Analysis API
  slug: portfolio-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investboard-com/openapi/investboard-com-portfolio-analysis-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: probed
name: Investboard Authentication
name_suffix: Authentication
oauth_flows: []
overview: Investboard declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Investboard
provider_slug: investboard-com
scheme_count: 2
schemes:
- note: No securitySchemes declared; keyless public access.
  surface: Public Calculator API and Public Portfolio Analysis API
  type: none
- authorization_server: https://clerk.investboard.com
  note: initialize/tools/list and the analyze_holdings, backtest_holdings, stress_test_holdings tools work without sign-in; other tools need account authorization.
  protected_resource_metadata: https://app.investboard.com/.well-known/oauth-protected-resource/mcp
  surface: Investboard MCP Server (https://app.investboard.com/mcp)
  type: oauth2
slug: investboard-com-authentication
source_filename: investboard-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Investboard authentication\ngenerated: '2026-12-02'\nmethod: probed\nsource: https://app.investboard.com/.well-known/oauth-protected-resource/mcp; https://investboard.com/api/v1/public/calculators/openapi.json\nschemes:\n- surface: Public Calculator API and Public Portfolio Analysis API\n  type: none\n  note: No securitySchemes declared; keyless public access.\n- surface: Investboard MCP Server (https://app.investboard.com/mcp)\n  type: oauth2\n  authorization_server: https://clerk.investboard.com\n  protected_resource_metadata: https://app.investboard.com/.well-known/oauth-protected-resource/mcp\n  note: initialize/tools/list and the analyze_holdings, backtest_holdings, stress_test_holdings tools work without sign-in; other tools need account authorization.\n"
source_yaml_url: https://artifacts.apis.io/investboard-com/authentication/investboard-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Portfolio
- Finance
- Investment
---
