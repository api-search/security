---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: the-tie-quant-api-openapi.yml
  format: yaml
  label: The Tie Quant API
  slug: the-tie-quant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-tie/openapi/the-tie-quant-api-openapi.yml
- filename: the-tie-unlocks-api-openapi.yml
  format: yaml
  label: The Tie Unlocks API
  slug: the-tie-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-tie/openapi/the-tie-unlocks-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: The Tie Authentication
name_suffix: Authentication
oauth_flows: []
overview: The Tie secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: The Tie
provider_slug: the-tie
scheme_count: 1
schemes:
- description: 'Docs: "To authenticate your requests, include the following header: Header Name: x-api-key, Header Value: Your API key". Keys are issued by your Account Manager or api@thetie.io; "This API key is unique to data access and will not be displayed in your Tie Terminal admin page."'
  in: header
  name: ApiKeyAuth
  parameter: x-api-key
  sources:
  - https://docs.thetie.io/reference/introduction
  - openapi/the-tie-api-quant-endpoints-api-openapi.yml
  - openapi/the-tie-api-quant-taxonomy-endpoints-api-openapi.yml
  - openapi/the-tie-api-unlocks-endpoints-api-openapi.yml
  type: apiKey
slug: the-tie-authentication
source_filename: the-tie-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.thetie.io/reference/introduction\ndocs: https://docs.thetie.io/reference/introduction\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: 'Docs: \"To authenticate your requests, include the following header: Header Name: x-api-key, Header Value: Your API key\". Keys are issued by your Account Manager or api@thetie.io; \"This API key is unique to data access and will not be displayed in your Tie Terminal admin page.\"'\n  sources:\n  - https://docs.thetie.io/reference/introduction\n  - openapi/the-tie-api-quant-endpoints-api-openapi.yml\n  - openapi/the-tie-api-quant-taxonomy-endpoints-api-openapi.yml\n  - openapi/the-tie-api-unlocks-endpoints-api-openapi.yml\nother_credentials:\n- surface: Historical flat files (S3 bucket s3://the-tie-flat-files/)\n  type: aws-access-key\n  description: '\"To download historical\
  \ flat files, you will need a set of AWS credentials that provide access to the S3 bucket where the data is stored. These credentials are separate from your API credentials and are used exclusively for backfilling historical data.\"'\n  source: https://docs.thetie.io/reference/historicalfiles-sentiment\n- surface: The Tie Fundraising MCP connector (Claude Desktop)\n  type: oauth2\n  description: '\"A browser window will open prompting you to sign in with your Tie Terminal credentials.\" Credentials are \"handled entirely by The Tie''s OAuth flow\". No scopes are documented.'\n  source: https://docs.thetie.io/reference/mcp-guide\nnotes: The fundraising/M&A and trending-news contracts declare no securitySchemes, but the docs state the x-api-key header applies to all requests under https://api-thetie.io/v3/quant. The /reference/authentication page is an unfilled placeholder (\"Set up the welcome page for your API...\").\n"
source_yaml_url: https://artifacts.apis.io/the-tie/authentication/the-tie-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Cryptocurrency
- Digital Assets
- Market Data
- Sentiment Analysis
- Financial Data
- Blockchain
- Staking
---
