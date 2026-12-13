---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lobstr-io-accounts-api-openapi.yml
  format: yaml
  label: lobstr.io Accounts API
  slug: lobstr-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-accounts-api-openapi.yml
- filename: lobstr-io-balance-api-openapi.yml
  format: yaml
  label: lobstr.io Balance API
  slug: lobstr-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-balance-api-openapi.yml
- filename: lobstr-io-catalog-api-openapi.yml
  format: yaml
  label: lobstr.io Catalog API
  slug: lobstr-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-catalog-api-openapi.yml
- filename: lobstr-io-feedback-api-openapi.yml
  format: yaml
  label: lobstr.io Feedback API
  slug: lobstr-io-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-feedback-api-openapi.yml
- filename: lobstr-io-oauth-api-openapi.yml
  format: yaml
  label: lobstr.io OAuth API
  slug: lobstr-io-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-oauth-api-openapi.yml
- filename: lobstr-io-run-api-openapi.yml
  format: yaml
  label: lobstr.io Run API
  slug: lobstr-io-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-run-api-openapi.yml
- filename: lobstr-io-runs-api-openapi.yml
  format: yaml
  label: lobstr.io Runs API
  slug: lobstr-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lobstr-io/openapi/lobstr-io-runs-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: lobstr.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: lobstr.io declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: lobstr.io
provider_slug: lobstr-io
scheme_count: 2
schemes:
- evidence: "Send it in the `Authorization` header:\n\n```bash\ncurl https://api.lobstr.io/v2/balance \\\n  -H \"Authorization: Bearer $LOBSTR_API_KEY\"\n```"
  header: Authorization
  how_to_obtain: Your API key is in the app, under API (https://app.lobstr.io/dashboard/api).
  location: header
  name: Bearer
  type: http-bearer
- evidence: 'Authorization: Token YOUR_API_KEY'
  header: Authorization
  how_to_obtain: You can obtain your API token from the API menu in your dashboard (https://app.lobstr.io/dashboard/api).
  location: header
  name: Token
  type: http-bearer
slug: lobstr-io-authentication
source_filename: lobstr-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.lobstr.io/authentication.md
source_yaml: "generated: '2026-12-05'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.lobstr.io/authentication.md\nsources:\n- https://docs.lobstr.io/authentication.md\n- https://docs.lobstr.io/docs/authentication.md\n- https://docs.lobstr.io/docs/rotate-api-key.md\n- https://docs.lobstr.io/quickstart.md\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: \"Send it in the `Authorization` header:\\n\\n```bash\\ncurl https://api.lobstr.io/v2/balance \\\\\\n  -H \\\"Authorization: Bearer $LOBSTR_API_KEY\\\"\\\n    \\n```\"\n  location: header\n  header: Authorization\n  how_to_obtain: Your API key is in the app, under API (https://app.lobstr.io/dashboard/api).\n- type: http-bearer\n  name: Token\n  evidence: 'Authorization: Token YOUR_API_KEY'\n  location: header\n  header: Authorization\n  how_to_obtain: You can obtain your API token from the API menu in your dashboard (https://app.lobstr.io/dashboard/api).\ndocs: https://docs.lobstr.io/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/lobstr-io/authentication/lobstr-io-authentication.yml
summary_line: 2 schemes
tags:
- Data Extraction
- Web Scraping
- AI Integration
- JSON:API
- MCP
---
