---
anonymous_access: false
api_key_in: []
api_specs:
- filename: waymark-network-contributors-json-api-openapi.yml
  format: yaml
  label: Waymark Contributors.json API
  slug: waymark-network-contributors-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-contributors-json-api-openapi.yml
- filename: waymark-network-drift-alerts-api-openapi.yml
  format: yaml
  label: Waymark Drift Alerts API
  slug: waymark-network-drift-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-drift-alerts-api-openapi.yml
- filename: waymark-network-drift-json-api-openapi.yml
  format: yaml
  label: Waymark Drift.json API
  slug: waymark-network-drift-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-drift-json-api-openapi.yml
- filename: waymark-network-freshness-api-openapi.yml
  format: yaml
  label: Waymark Freshness API
  slug: waymark-network-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-freshness-api-openapi.yml
- filename: waymark-network-keys-api-openapi.yml
  format: yaml
  label: Waymark Keys API
  slug: waymark-network-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-keys-api-openapi.yml
- filename: waymark-network-r-api-openapi.yml
  format: yaml
  label: Waymark R API
  slug: waymark-network-r-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-r-api-openapi.yml
- filename: waymark-network-search-api-openapi.yml
  format: yaml
  label: Waymark Search API
  slug: waymark-network-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-search-api-openapi.yml
- filename: waymark-network-stats-api-openapi.yml
  format: yaml
  label: Waymark Stats API
  slug: waymark-network-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-stats-api-openapi.yml
- filename: waymark-network-usage-api-openapi.yml
  format: yaml
  label: Waymark Usage API
  slug: waymark-network-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/waymark-network/openapi/waymark-network-usage-api-openapi.yml
auth_types: []
description: Authentication schemes described in Waymark guides
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Waymark Authentication
name_suffix: Authentication
oauth_flows: []
overview: Waymark declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Waymark
provider_slug: waymark-network
scheme_count: 2
schemes:
- evidence: OAuth2 (authorization code) → tokens per realm (company);
  flows:
  - authorization_code
  name: OAuth 2.0
  type: oauth2
- evidence: Sign requests using OAuth 1.0a (HMAC-SHA256); the Authorization header must include oauth_consumer_key, oauth_token, oauth_signature_method, oauth_timestamp, oauth_nonce, oauth_version, and oauth_signature — plus 'realm' set to your account ID.
  header: Authorization
  how_to_obtain: Create an Integration record to get Consumer Key and Consumer Secret, then generate an Access Token and Token Secret for a dedicated employee role.
  location: header
  name: Token-Based Authentication (OAuth 1.0a)
  type: other
slug: waymark-network-authentication
source_filename: waymark-network-authentication.yml
source_heading: Authentication Profile
source_url: https://waymark.network/guides/quickbooks-oauth-refresh-token-rotation
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://waymark.network/guides/quickbooks-oauth-refresh-token-rotation\nsources:\n- https://waymark.network/guides/quickbooks-oauth-refresh-token-rotation\n- https://waymark.network/guides/netsuite-suitetalk-auth\n- https://waymark.network/guides/docusign-embedded-signing\ndescription: Authentication schemes described in Waymark guides\nschemes:\n- type: oauth2\n  name: OAuth 2.0\n  evidence: OAuth2 (authorization code) → tokens per realm (company);\n  flows:\n  - authorization_code\n- type: other\n  name: Token-Based Authentication (OAuth 1.0a)\n  evidence: Sign requests using OAuth 1.0a (HMAC-SHA256); the Authorization header must include oauth_consumer_key, oauth_token, oauth_signature_method,\n    oauth_timestamp, oauth_nonce, oauth_version, and oauth_signature — plus 'realm' set to your account ID.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an Integration\
  \ record to get Consumer Key and Consumer Secret, then generate an Access Token and Token Secret for a dedicated\n    employee role.\ndocs: https://waymark.network/guides/quickbooks-oauth-refresh-token-rotation\n"
source_yaml_url: https://artifacts.apis.io/waymark-network/authentication/waymark-network-authentication.yml
summary_line: 2 schemes
tags:
- AI Agents
- Procedural knowledge
- Developer Tools
- Integration
---
