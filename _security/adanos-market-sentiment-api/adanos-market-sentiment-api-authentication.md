---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: adanos-market-sentiment-api-health-check-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Health Check API
  slug: adanos-market-sentiment-api-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-health-check-api-openapi.yml
- filename: adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Polymarket Stocks API
  slug: adanos-market-sentiment-api-polymarket-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-reddit-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Reddit Stocks API
  slug: adanos-market-sentiment-api-reddit-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-reddit-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API X/Twitter Stocks API
  slug: adanos-market-sentiment-api-x-twitter-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-finance-sentiment-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Finance Sentiment API
  slug: adanos-market-sentiment-api-finance-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-finance-sentiment-api-openapi.yml
- filename: adanos-market-sentiment-api-news-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API News Stocks API
  slug: adanos-market-sentiment-api-news-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-news-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-reddit-crypto-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Reddit Crypto API
  slug: adanos-market-sentiment-api-reddit-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-reddit-crypto-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: Adanos Market Sentiment API Authentication
name_suffix: Authentication
oauth_flows: []
overview: Adanos Market Sentiment API secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Adanos Market Sentiment API
provider_slug: adanos-market-sentiment-api
scheme_count: 2
schemes:
- description: 'API key for authentication.


    Get your API key at https://adanos.org/register.


    Format: `sk_live_` followed by 32 hexadecimal characters. Example: `REDACTED_STRIPE_KEY`.'
  in: header
  name: ApiKeyAuth
  parameter: X-API-Key
  sources:
  - openapi/adanos-market-sentiment-api-news-openapi.yaml
  - openapi/adanos-market-sentiment-api-openapi.json
  - openapi/adanos-market-sentiment-api-polymarket-openapi.yaml
  - openapi/adanos-market-sentiment-api-reddit-crypto-openapi.yaml
  - openapi/adanos-market-sentiment-api-reddit-openapi.yaml
  - openapi/adanos-market-sentiment-api-sentiment-openapi.yaml
  - openapi/adanos-market-sentiment-api-x-openapi.yaml
  type: apiKey
- authorization_url: https://adanos.com/api/auth/oauth2/authorize
  dpop: true
  evidence:
  - https://adanos.com/.well-known/oauth-protected-resource
  - https://adanos.com/.well-known/oauth-authorization-server
  flows:
  - authorization_code
  name: mcp-oauth
  note: Probed 2026-11-25; applies to the remote MCP server only (REST uses X-API-Key).
  registration_url: https://adanos.com/api/auth/oauth2/register
  scopes:
  - read
  - offline_access
  surface: https://adanos.com/mcp
  token_url: https://adanos.com/api/auth/oauth2/token
  type: oauth2
slug: adanos-market-sentiment-api-authentication
source_filename: adanos-market-sentiment-api-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/adanos-market-sentiment-api-news-openapi.yaml, openapi/adanos-market-sentiment-api-openapi.json, openapi/adanos-market-sentiment-api-polymarket-openapi.yaml,\n  openapi/adanos-market-sentiment-api-reddit-crypto-openapi.yaml, openapi/adanos-market-sentiment-api-reddit-openapi.yaml,\n  openapi/adanos-market-sentiment-api-sentiment-openapi.yaml, openapi/adanos-market-sentiment-api-x-openapi.yaml, https://adanos.com/.well-known/oauth-authorization-server\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKeyAuth\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  description: 'API key for authentication.\n\n\n    Get your API key at https://adanos.org/register.\n\n\n    Format: `sk_live_` followed by 32 hexadecimal characters. Example: `REDACTED_STRIPE_KEY`.'\n  sources:\n  - openapi/adanos-market-sentiment-api-news-openapi.yaml\n  - openapi/adanos-market-sentiment-api-openapi.json\n  -\
  \ openapi/adanos-market-sentiment-api-polymarket-openapi.yaml\n  - openapi/adanos-market-sentiment-api-reddit-crypto-openapi.yaml\n  - openapi/adanos-market-sentiment-api-reddit-openapi.yaml\n  - openapi/adanos-market-sentiment-api-sentiment-openapi.yaml\n  - openapi/adanos-market-sentiment-api-x-openapi.yaml\n- name: mcp-oauth\n  type: oauth2\n  surface: https://adanos.com/mcp\n  flows:\n  - authorization_code\n  authorization_url: https://adanos.com/api/auth/oauth2/authorize\n  token_url: https://adanos.com/api/auth/oauth2/token\n  registration_url: https://adanos.com/api/auth/oauth2/register\n  scopes:\n  - read\n  - offline_access\n  dpop: true\n  evidence:\n  - https://adanos.com/.well-known/oauth-protected-resource\n  - https://adanos.com/.well-known/oauth-authorization-server\n  note: Probed 2026-11-25; applies to the remote MCP server only (REST uses X-API-Key).\n"
source_yaml_url: https://artifacts.apis.io/adanos-market-sentiment-api/authentication/adanos-market-sentiment-api-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Markets
- Sentiment
- Stocks
- Cryptocurrency
- Finance
- Trading
- Social Data
- News
- Prediction Markets
- Reddit
- X / Twitter
- Polymarket
- AI Agents
- REST API
- OpenAPI
- llms.txt
- Agent Skills
---
