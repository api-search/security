---
anonymous_access: false
api_key_in: []
api_specs:
- filename: predictasiax-com-apps-api-openapi.yml
  format: yaml
  label: PredictAsiaX Apps API
  slug: predictasiax-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-apps-api-openapi.yml
- filename: predictasiax-com-attribution-api-openapi.yml
  format: yaml
  label: PredictAsiaX Attribution API
  slug: predictasiax-com-attribution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-attribution-api-openapi.yml
- filename: predictasiax-com-audit-api-openapi.yml
  format: yaml
  label: PredictAsiaX Audit API
  slug: predictasiax-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-audit-api-openapi.yml
- filename: predictasiax-com-auth-api-openapi.yml
  format: yaml
  label: PredictAsiaX Auth API
  slug: predictasiax-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-auth-api-openapi.yml
- filename: predictasiax-com-builders-api-openapi.yml
  format: yaml
  label: PredictAsiaX Builders API
  slug: predictasiax-com-builders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-builders-api-openapi.yml
- filename: predictasiax-com-composer-api-openapi.yml
  format: yaml
  label: PredictAsiaX Composer API
  slug: predictasiax-com-composer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-composer-api-openapi.yml
- filename: predictasiax-com-data-api-openapi.yml
  format: yaml
  label: PredictAsiaX Data API
  slug: predictasiax-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-data-api-openapi.yml
- filename: predictasiax-com-discovery-api-openapi.yml
  format: yaml
  label: PredictAsiaX Discovery API
  slug: predictasiax-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-discovery-api-openapi.yml
- filename: predictasiax-com-liquidity-api-openapi.yml
  format: yaml
  label: PredictAsiaX Liquidity API
  slug: predictasiax-com-liquidity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-liquidity-api-openapi.yml
- filename: predictasiax-com-marketplace-api-openapi.yml
  format: yaml
  label: PredictAsiaX Marketplace API
  slug: predictasiax-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-marketplace-api-openapi.yml
- filename: predictasiax-com-oracle-api-openapi.yml
  format: yaml
  label: PredictAsiaX Oracle API
  slug: predictasiax-com-oracle-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-oracle-api-openapi.yml
- filename: predictasiax-com-orders-api-openapi.yml
  format: yaml
  label: PredictAsiaX Orders API
  slug: predictasiax-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-orders-api-openapi.yml
- filename: predictasiax-com-portfolio-api-openapi.yml
  format: yaml
  label: PredictAsiaX Portfolio API
  slug: predictasiax-com-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-portfolio-api-openapi.yml
- filename: predictasiax-com-provider-keys-api-openapi.yml
  format: yaml
  label: PredictAsiaX Provider Keys API
  slug: predictasiax-com-provider-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-provider-keys-api-openapi.yml
- filename: predictasiax-com-revenue-api-openapi.yml
  format: yaml
  label: PredictAsiaX Revenue API
  slug: predictasiax-com-revenue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-revenue-api-openapi.yml
- filename: predictasiax-com-sandbox-api-openapi.yml
  format: yaml
  label: PredictAsiaX Sandbox API
  slug: predictasiax-com-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-sandbox-api-openapi.yml
- filename: predictasiax-com-subaccounts-api-openapi.yml
  format: yaml
  label: PredictAsiaX Subaccounts API
  slug: predictasiax-com-subaccounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-subaccounts-api-openapi.yml
- filename: predictasiax-com-webhooks-api-openapi.yml
  format: yaml
  label: PredictAsiaX Webhooks API
  slug: predictasiax-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predictasiax-com/openapi/predictasiax-com-webhooks-api-openapi.yml
auth_types: []
description: Authentication schemes for PredictAsiaX API
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: PredictAsiaX Authentication
name_suffix: Authentication
oauth_flows: []
overview: PredictAsiaX declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: PredictAsiaX
provider_slug: predictasiax-com
scheme_count: 3
schemes:
- evidence: 'Every authenticated request carries Authorization: Bearer <token> . The token is either an sk_live_* API key (machine partners) or an OAuth 2.1 access token (hosted apps that act on behalf of a user).'
  header: Authorization
  how_to_obtain: Mint a key via POST /v1/sandbox-keys (sandbox) or POST /v1/apply (live) which returns a sk_live_* key.
  location: header
  name: API Key (Bearer)
  type: http-bearer
- authorize_url: https://connect.predictasiax.com/authorize
  evidence: 'For hosted apps that act on behalf of a PredictAsiaX user. Full flow lives at connect.predictasiax.com : authorize → callback with code + PKCE code_verifier → POST /oauth/token → receive access_token (short-lived) + refresh_token (rotating).'
  flows:
  - authorization_code
  header: Authorization
  how_to_obtain: Register an OAuth app and follow the PKCE authorization flow to obtain an access token.
  location: header
  name: OAuth 2.1 + PKCE
  type: oauth2
- evidence: HMAC request signing ( PAX-* headers) is live for any active API key — see section 3 .
  how_to_obtain: Use an active API key (sk_live_*) which includes a signing secret; include PAX-ADDRESS, PAX-TIMESTAMP, PAX-NONCE, and PAX-SIGNATURE headers per request.
  location: header
  name: HMAC request signing
  type: hmac
slug: predictasiax-com-authentication
source_filename: predictasiax-com-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.predictasiax.com/auth
source_yaml: "generated: '2026-11-21'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.predictasiax.com/auth\nsources:\n- https://docs.predictasiax.com/auth\n- https://docs.predictasiax.com/webhook-signing\n- https://docs.predictasiax.com/getting-started\ndescription: Authentication schemes for PredictAsiaX API\nschemes:\n- type: http-bearer\n  name: API Key (Bearer)\n  evidence: 'Every authenticated request carries Authorization: Bearer <token> . The token is either an sk_live_* API key (machine partners) or\n    an OAuth 2.1 access token (hosted apps that act on behalf of a user).'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a key via POST /v1/sandbox-keys (sandbox) or POST /v1/apply (live) which returns a sk_live_* key.\n- type: oauth2\n  name: OAuth 2.1 + PKCE\n  evidence: 'For hosted apps that act on behalf of a PredictAsiaX user. Full flow lives at connect.predictasiax.com : authorize → callback with\n    code + PKCE code_verifier\
  \ → POST /oauth/token → receive access_token (short-lived) + refresh_token (rotating).'\n  location: header\n  header: Authorization\n  flows:\n  - authorization_code\n  authorize_url: https://connect.predictasiax.com/authorize\n  how_to_obtain: Register an OAuth app and follow the PKCE authorization flow to obtain an access token.\n- type: hmac\n  name: HMAC request signing\n  evidence: HMAC request signing ( PAX-* headers) is live for any active API key — see section 3 .\n  location: header\n  how_to_obtain: Use an active API key (sk_live_*) which includes a signing secret; include PAX-ADDRESS, PAX-TIMESTAMP, PAX-NONCE, and PAX-SIGNATURE\n    headers per request.\ndocs: https://docs.predictasiax.com/auth\n"
source_yaml_url: https://artifacts.apis.io/predictasiax-com/authentication/predictasiax-com-authentication.yml
summary_line: 3 schemes
tags:
- Prediction-Market
- Multi-Chain
- Trading
- Cryptocurrency
- Finance
- Sports
- Technology
- Entertainment
---
