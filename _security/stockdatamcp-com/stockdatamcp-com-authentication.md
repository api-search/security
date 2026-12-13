---
anonymous_access: false
api_key_in: []
api_specs:
- filename: stockdatamcp-com-earnings-api-openapi.yml
  format: yaml
  label: Stock Data MCP Earnings API
  slug: stockdatamcp-com-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-earnings-api-openapi.yml
- filename: stockdatamcp-com-feedback-api-openapi.yml
  format: yaml
  label: Stock Data MCP Feedback API
  slug: stockdatamcp-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-feedback-api-openapi.yml
- filename: stockdatamcp-com-filings-api-openapi.yml
  format: yaml
  label: Stock Data MCP Filings API
  slug: stockdatamcp-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-filings-api-openapi.yml
- filename: stockdatamcp-com-funds-api-openapi.yml
  format: yaml
  label: Stock Data MCP Funds API
  slug: stockdatamcp-com-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-funds-api-openapi.yml
- filename: stockdatamcp-com-insider-api-openapi.yml
  format: yaml
  label: Stock Data MCP Insider API
  slug: stockdatamcp-com-insider-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-insider-api-openapi.yml
- filename: stockdatamcp-com-stocks-api-openapi.yml
  format: yaml
  label: Stock Data MCP Stocks API
  slug: stockdatamcp-com-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdatamcp-com/openapi/stockdatamcp-com-stocks-api-openapi.yml
auth_types: []
description: Authentication for Stock Data MCP
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Stock Data MCP Authentication
name_suffix: Authentication
oauth_flows: []
overview: Stock Data MCP declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Stock Data MCP
provider_slug: stockdatamcp-com
scheme_count: 1
schemes:
- authorize_url: https://stockdatamcp.com/agent/start
  evidence: 'Get an API key (keys start with `sdm_`). If the user has one, use it. Otherwise ask the user to approve one in their browser:'
  header: Authorization
  how_to_obtain: Obtain an API key via POST to https://stockdatamcp.com/agent/start and poll https://stockdatamcp.com/agent/token until approved.
  location: header
  name: Bearer
  type: http-bearer
slug: stockdatamcp-com-authentication
source_filename: stockdatamcp-com-authentication.yml
source_heading: Authentication Profile
source_url: https://stockdatamcp.com/connect.md
source_yaml: "generated: '2026-12-09'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://stockdatamcp.com/connect.md\nsources:\n- https://stockdatamcp.com/connect.md\n- https://stockdatamcp.com/agent-setup.md\ndescription: Authentication for Stock Data MCP\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Get an API key (keys start with `sdm_`). If the user has one, use it. Otherwise ask the user to approve one in their browser:'\n  location: header\n  header: Authorization\n  authorize_url: https://stockdatamcp.com/agent/start\n  how_to_obtain: Obtain an API key via POST to https://stockdatamcp.com/agent/start and poll https://stockdatamcp.com/agent/token until approved.\ndocs: https://stockdatamcp.com/connect.md\n"
source_yaml_url: https://artifacts.apis.io/stockdatamcp-com/authentication/stockdatamcp-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- Stock Data
- AI Integration
---
