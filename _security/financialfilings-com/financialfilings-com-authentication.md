---
anonymous_access: false
api_key_in: []
api_specs:
- filename: financialfilings-com-openapi.yml
  format: yaml
  label: Financial Filings API
  slug: financial-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-openapi.yml
- filename: financialfilings-com-account-api-openapi.yml
  format: yaml
  label: FinancialFilings Account API
  slug: financialfilings-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-account-api-openapi.yml
- filename: financialfilings-com-agent-account-api-openapi.yml
  format: yaml
  label: FinancialFilings Agent Account API
  slug: financialfilings-com-agent-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-agent-account-api-openapi.yml
- filename: financialfilings-com-companies-api-openapi.yml
  format: yaml
  label: FinancialFilings Companies API
  slug: financialfilings-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-companies-api-openapi.yml
- filename: financialfilings-com-countries-api-openapi.yml
  format: yaml
  label: FinancialFilings Countries API
  slug: financialfilings-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-countries-api-openapi.yml
- filename: financialfilings-com-filing-categories-api-openapi.yml
  format: yaml
  label: FinancialFilings Filing Categories API
  slug: financialfilings-com-filing-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-filing-categories-api-openapi.yml
- filename: financialfilings-com-filing-types-api-openapi.yml
  format: yaml
  label: FinancialFilings Filing Types API
  slug: financialfilings-com-filing-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-filing-types-api-openapi.yml
- filename: financialfilings-com-filings-api-openapi.yml
  format: yaml
  label: FinancialFilings Filings API
  slug: financialfilings-com-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-filings-api-openapi.yml
- filename: financialfilings-com-financial-data-api-openapi.yml
  format: yaml
  label: FinancialFilings Financial Data API
  slug: financialfilings-com-financial-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-financial-data-api-openapi.yml
- filename: financialfilings-com-isic-classifications-api-openapi.yml
  format: yaml
  label: FinancialFilings ISIC Classifications API
  slug: financialfilings-com-isic-classifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-isic-classifications-api-openapi.yml
- filename: financialfilings-com-isins-api-openapi.yml
  format: yaml
  label: FinancialFilings ISINs API
  slug: financialfilings-com-isins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-isins-api-openapi.yml
- filename: financialfilings-com-languages-api-openapi.yml
  format: yaml
  label: FinancialFilings Languages API
  slug: financialfilings-com-languages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-languages-api-openapi.yml
- filename: financialfilings-com-security-listings-api-openapi.yml
  format: yaml
  label: FinancialFilings Security Listings API
  slug: financialfilings-com-security-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-security-listings-api-openapi.yml
- filename: financialfilings-com-sources-api-openapi.yml
  format: yaml
  label: FinancialFilings Sources API
  slug: financialfilings-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-sources-api-openapi.yml
- filename: financialfilings-com-watchlist-api-openapi.yml
  format: yaml
  label: FinancialFilings Watchlist API
  slug: financialfilings-com-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-watchlist-api-openapi.yml
- filename: financialfilings-com-webhooks-management-api-openapi.yml
  format: yaml
  label: FinancialFilings Webhooks (Management) API
  slug: financialfilings-com-webhooks-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/financialfilings-com/openapi/financialfilings-com-webhooks-management-api-openapi.yml
auth_types: []
description: Authentication is performed via OAuth 2.0 using a free FinancialFilings account. The flow occurs in the browser where the user signs in; no API key is required.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: FinancialFilings Authentication
name_suffix: Authentication
oauth_flows: []
overview: FinancialFilings declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: FinancialFilings
provider_slug: financialfilings-com
scheme_count: 1
schemes:
- evidence: Auth OAuth 2.0 · free account
  how_to_obtain: Sign in with a free FinancialFilings account via the browser (OAuth flow).
  name: OAuth 2.0
  type: oauth2
slug: financialfilings-com-authentication
source_filename: financialfilings-com-authentication.yml
source_heading: Authentication Profile
source_url: https://financialfilings.com/mcp/
source_yaml: "generated: '2026-10-30'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://financialfilings.com/mcp/\nsources:\n- https://financialfilings.com/mcp/\n- https://financialfilings.com/integrations/claude/\n- https://financialfilings.com/integrations/claude-code/\n- https://financialfilings.com/integrations/chatgpt/\ndescription: Authentication is performed via OAuth 2.0 using a free FinancialFilings account. The flow occurs in the browser where the user signs\n  in; no API key is required.\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: Auth OAuth 2.0 · free account\n  how_to_obtain: Sign in with a free FinancialFilings account via the browser (OAuth flow).\ndocs: https://financialfilings.com/mcp/\n"
source_yaml_url: https://artifacts.apis.io/financialfilings-com/authentication/financialfilings-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Financial Data
- Filings
- Market Data
- Research
---
