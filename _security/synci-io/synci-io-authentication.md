---
anonymous_access: false
api_key_in: []
api_specs:
- filename: synci-io-accounts-api-openapi.yml
  format: yaml
  label: Synci Accounts API
  slug: synci-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-accounts-api-openapi.yml
- filename: synci-io-connections-api-openapi.yml
  format: yaml
  label: Synci Connections API
  slug: synci-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-connections-api-openapi.yml
- filename: synci-io-google-sheets-api-openapi.yml
  format: yaml
  label: Synci Google Sheets API
  slug: synci-io-google-sheets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-google-sheets-api-openapi.yml
- filename: synci-io-imports-api-openapi.yml
  format: yaml
  label: Synci Imports API
  slug: synci-io-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-imports-api-openapi.yml
- filename: synci-io-institutions-api-openapi.yml
  format: yaml
  label: Synci Institutions API
  slug: synci-io-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-institutions-api-openapi.yml
- filename: synci-io-investments-api-openapi.yml
  format: yaml
  label: Synci Investments API
  slug: synci-io-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-investments-api-openapi.yml
- filename: synci-io-loans-api-openapi.yml
  format: yaml
  label: Synci Loans API
  slug: synci-io-loans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-loans-api-openapi.yml
- filename: synci-io-lunch-money-api-openapi.yml
  format: yaml
  label: Synci Lunch Money API
  slug: synci-io-lunch-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-lunch-money-api-openapi.yml
- filename: synci-io-manual-accounts-api-openapi.yml
  format: yaml
  label: Synci Manual accounts API
  slug: synci-io-manual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-manual-accounts-api-openapi.yml
- filename: synci-io-notion-api-openapi.yml
  format: yaml
  label: Synci Notion API
  slug: synci-io-notion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-notion-api-openapi.yml
- filename: synci-io-rule-logs-api-openapi.yml
  format: yaml
  label: Synci Rule Logs API
  slug: synci-io-rule-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-rule-logs-api-openapi.yml
- filename: synci-io-rules-api-openapi.yml
  format: yaml
  label: Synci Rules API
  slug: synci-io-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-rules-api-openapi.yml
- filename: synci-io-simplefin-api-openapi.yml
  format: yaml
  label: Synci Simple FIN API
  slug: synci-io-simplefin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-simplefin-api-openapi.yml
- filename: synci-io-transactions-api-openapi.yml
  format: yaml
  label: Synci Transactions API
  slug: synci-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transactions-api-openapi.yml
- filename: synci-io-transfer-links-api-openapi.yml
  format: yaml
  label: Synci Transfer Links API
  slug: synci-io-transfer-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transfer-links-api-openapi.yml
- filename: synci-io-transfer-logs-api-openapi.yml
  format: yaml
  label: Synci Transfer Logs API
  slug: synci-io-transfer-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-transfer-logs-api-openapi.yml
- filename: synci-io-user-api-openapi.yml
  format: yaml
  label: Synci User API
  slug: synci-io-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-user-api-openapi.yml
- filename: synci-io-webhooks-api-openapi.yml
  format: yaml
  label: Synci Webhooks API
  slug: synci-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-webhooks-api-openapi.yml
- filename: synci-io-ynab-api-openapi.yml
  format: yaml
  label: Synci YNAB API
  slug: synci-io-ynab-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synci-io/openapi/synci-io-ynab-api-openapi.yml
auth_types: []
description: Authentication methods for Synci API
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Synci Authentication
name_suffix: Authentication
oauth_flows: []
overview: Synci declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Synci
provider_slug: synci-io
scheme_count: 2
schemes:
- evidence: 'Every API request is authenticated with a Bearer token in the `Authorization` header:'
  header: Authorization
  how_to_obtain: Create a Personal access token in the Synci dashboard under Developers → API tokens, or obtain an OAuth access token via the OAuth flow.
  location: header
  name: Bearer
  type: http-bearer
- authorize_url: https://api.synci.io/oauth/authorize
  evidence: Synci implements **OAuth 2.0 authorization code grant with PKCE**.
  flows:
  - authorization_code
  how_to_obtain: Register an OAuth app in the Synci dashboard under Developers → Apps, then follow the authorization code flow with PKCE as described in the OAuth guide.
  name: OAuth2
  scopes:
  - profile:read
  - accounts:read
  - accounts:write
  - transactions:read
  - transactions:write
  - sensitive:read
  - financial-connections:read
  - financial-connections:write
  - transfer-links:read
  - transfer-links:write
  - rules:read
  - rules:write
  - webhooks:read
  - webhooks:write
  - destinations:read
  - destinations:write
  type: oauth2
slug: synci-io-authentication
source_filename: synci-io-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.synci.io/guides/authentication.md
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.synci.io/guides/authentication.md\nsources:\n- https://docs.synci.io/guides/authentication.md\n- https://docs.synci.io/guides/oauth.md\n- https://docs.synci.io/api-reference/simplefin/regenerate-setup-token.md\n- https://docs.synci.io/api-reference/simplefin/revoke-access-credentials.md\ndescription: Authentication methods for Synci API\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Every API request is authenticated with a Bearer token in the `Authorization` header:'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a Personal access token in the Synci dashboard under Developers → API tokens, or obtain an OAuth access token via the\n    OAuth flow.\n- type: oauth2\n  name: OAuth2\n  evidence: Synci implements **OAuth 2.0 authorization code grant with PKCE**.\n  flows:\n  - authorization_code\n  authorize_url: https://api.synci.io/oauth/authorize\n\
  \  scopes:\n  - profile:read\n  - accounts:read\n  - accounts:write\n  - transactions:read\n  - transactions:write\n  - sensitive:read\n  - financial-connections:read\n  - financial-connections:write\n  - transfer-links:read\n  - transfer-links:write\n  - rules:read\n  - rules:write\n  - webhooks:read\n  - webhooks:write\n  - destinations:read\n  - destinations:write\n  how_to_obtain: Register an OAuth app in the Synci dashboard under Developers → Apps, then follow the authorization code flow with PKCE as described\n    in the OAuth guide.\ndocs: https://docs.synci.io/guides/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/synci-io/authentication/synci-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Fintech
- Banking
- Artificial Intelligence
- Integration
---
