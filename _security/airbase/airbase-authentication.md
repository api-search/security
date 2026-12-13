---
anonymous_access: false
api_key_in: []
api_specs:
- filename: airbase-openapi-generated.yml
  format: yaml
  label: Airbase API
  slug: airbase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/airbase/openapi/_ae-authored/airbase-openapi-generated.yml
auth_types: []
description: Paylocity APIs use OAuth 2.0 Client Credentials flow. Calls include an Authorization header with a Bearer token. Webhooks API also supports HMAC‑SHA256 signatures for inbound webhook verification.
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Airbase Authentication
name_suffix: Authentication
oauth_flows: []
overview: Airbase declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Airbase
provider_slug: airbase
scheme_count: 3
schemes:
- evidence: Paylocity APIs utilize the Client Credentials flow from OAuth2 for authentication. This means that every call to a Paylocity API will include an HTTP Header named Authorization with a value that includes a short-lived bearer token obtained from the Paylocity Identity Provider (IDP).
  flows:
  - client_credentials
  how_to_obtain: Obtain a client_id and secret from the developer portal, then POST to the /token endpoint with grant_type=client_credentials.
  name: Paylocity OAuth2
  token_url: https://dc1demogwext.paylocity.com/public/security/v1/token
  type: oauth2
- evidence: 'Sample HTTP Header: Authorization: Bearer TOKEN_GOES_HERE'
  header: Authorization
  how_to_obtain: Use the bearer token obtained via the OAuth2 client credentials flow.
  location: header
  name: Authorization Header
  type: http-bearer
- evidence: When Paylocity sends a webhook to your endpoint, it signs the request with HMAC‑SHA256. Your application recalculates the signature with the shared ...
  header: Signature
  how_to_obtain: Shared secret is provided when configuring the webhook subscription.
  location: header
  name: Webhook HMAC‑SHA256 Signature
  type: hmac
slug: airbase-authentication
source_filename: airbase-authentication.yml
source_heading: Authentication Profile
source_url: https://developer.paylocity.com/integrations/reference/authentication
source_yaml: "generated: '2026-12-07'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://developer.paylocity.com/integrations/reference/authentication\nsources:\n- https://developer.paylocity.com/integrations/reference/authentication\n- https://developer.paylocity.com/integrations/reference/webhooks-authentication\n- https://developer.paylocity.com/integrations/reference/authentication-weblink\ndescription: Paylocity APIs use OAuth 2.0 Client Credentials flow. Calls include an Authorization header with a Bearer token. Webhooks API also\n  supports HMAC‑SHA256 signatures for inbound webhook verification.\nschemes:\n- type: oauth2\n  name: Paylocity OAuth2\n  evidence: Paylocity APIs utilize the Client Credentials flow from OAuth2 for authentication. This means that every call to a Paylocity API will\n    include an HTTP Header named Authorization with a value that includes a short-lived bearer token obtained from the Paylocity Identity Provider\n    (IDP).\n\
  \  flows:\n  - client_credentials\n  token_url: https://dc1demogwext.paylocity.com/public/security/v1/token\n  how_to_obtain: Obtain a client_id and secret from the developer portal, then POST to the /token endpoint with grant_type=client_credentials.\n- type: http-bearer\n  name: Authorization Header\n  evidence: 'Sample HTTP Header: Authorization: Bearer TOKEN_GOES_HERE'\n  location: header\n  header: Authorization\n  how_to_obtain: Use the bearer token obtained via the OAuth2 client credentials flow.\n- type: hmac\n  name: Webhook HMAC‑SHA256 Signature\n  evidence: When Paylocity sends a webhook to your endpoint, it signs the request with HMAC‑SHA256. Your application recalculates the signature\n    with the shared ...\n  location: header\n  header: Signature\n  how_to_obtain: Shared secret is provided when configuring the webhook subscription.\ndocs: https://developer.paylocity.com/integrations/reference/authentication\n"
source_yaml_url: https://artifacts.apis.io/airbase/authentication/airbase-authentication.yml
summary_line: 3 schemes
tags:
- Spend Management
- Accounts Payable
- Bill Pay
- Procurement
- Corporate Cards
- Expense Management
- Fintech
- Paylocity
- Gated API
---
