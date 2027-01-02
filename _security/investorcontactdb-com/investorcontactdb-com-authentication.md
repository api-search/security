---
anonymous_access: false
api_key_in: []
api_specs:
- filename: investorcontactdb-com-account-api-openapi.yml
  format: yaml
  label: InvestorContactDB Account API
  slug: investorcontactdb-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-account-api-openapi.yml
- filename: investorcontactdb-com-contacts-api-openapi.yml
  format: yaml
  label: InvestorContactDB Contacts API
  slug: investorcontactdb-com-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-contacts-api-openapi.yml
- filename: investorcontactdb-com-firms-api-openapi.yml
  format: yaml
  label: InvestorContactDB Firms API
  slug: investorcontactdb-com-firms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-firms-api-openapi.yml
- filename: investorcontactdb-com-investment-events-api-openapi.yml
  format: yaml
  label: InvestorContactDB Investment Events API
  slug: investorcontactdb-com-investment-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-investment-events-api-openapi.yml
- filename: investorcontactdb-com-metadata-api-openapi.yml
  format: yaml
  label: InvestorContactDB Metadata API
  slug: investorcontactdb-com-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-metadata-api-openapi.yml
- filename: investorcontactdb-com-people-api-openapi.yml
  format: yaml
  label: InvestorContactDB People API
  slug: investorcontactdb-com-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/investorcontactdb-com/openapi/investorcontactdb-com-people-api-openapi.yml
auth_types: []
description: Create and revoke server-side API keys on a Pro account. Sign in to the API dashboard, choose a name for your key and copy its value into your server environment as INVESTORS_API_KEY. Use the key in the HTTP Authorization header with the Bearer scheme.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: InvestorContactDB Authentication
name_suffix: Authentication
oauth_flows: []
overview: InvestorContactDB declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: InvestorContactDB
provider_slug: investorcontactdb-com
scheme_count: 1
schemes:
- evidence: Use the key in the HTTP Authorization header with the Bearer scheme.
  header: Authorization
  how_to_obtain: Create a server‑side API key in the API dashboard (requires a Pro account).
  location: header
  name: Bearer
  type: http-bearer
slug: investorcontactdb-com-authentication
source_filename: investorcontactdb-com-authentication.yml
source_heading: Authentication Profile
source_url: https://investorcontactdb.com/docs/authentication
source_yaml: "generated: '2026-12-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://investorcontactdb.com/docs/authentication\nsources:\n- https://investorcontactdb.com/docs/authentication\ndescription: Create and revoke server-side API keys on a Pro account. Sign in to the API dashboard, choose a name for your key and copy its value\n  into your server environment as INVESTORS_API_KEY. Use the key in the HTTP Authorization header with the Bearer scheme.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: Use the key in the HTTP Authorization header with the Bearer scheme.\n  location: header\n  header: Authorization\n  how_to_obtain: Create a server‑side API key in the API dashboard (requires a Pro account).\ndocs: https://investorcontactdb.com/docs/authentication\n"
source_yaml_url: https://artifacts.apis.io/investorcontactdb-com/authentication/investorcontactdb-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Finance
- Investment
- Directory
- Data
---
