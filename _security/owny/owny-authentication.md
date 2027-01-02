---
anonymous_access: false
api_key_in: []
api_specs:
- filename: owny-openapi-generated.yml
  format: yaml
  label: OWNY External API
  slug: owny-external-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/owny/openapi/_ae-authored/owny-openapi-generated.yml
auth_types: []
description: The OWNY External API uses short-lived Bearer access tokens paired with refresh tokens. Owny provisions a clientId (UUID, one per environment) and clientSecret per integration; the client exchanges them in a JSON body at POST /v1/auth/token for a 30-minute access token and a rotating refresh token. API keys are issued to the account you act as in the Owny portal (Settings -> API Keys), not to the person who creates them.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OWNY Authentication
name_suffix: Authentication
oauth_flows: []
overview: OWNY declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OWNY
provider_slug: owny
scheme_count: 1
schemes:
- credential_exchange: POST /v1/auth/token with a JSON body { "clientId", "clientSecret" }; returns accessToken, refreshToken, tokenType (always Bearer), expiresIn, scope
  evidence: The Owny External API uses short-lived Bearer access tokens paired with refresh tokens.
  header: Authorization
  how_to_obtain: API credentials (clientId and clientSecret) provided by your Owny account manager; create or rotate keys under Settings -> API Keys in the Owny portal.
  in: header
  name: Bearer access token
  note: The token exchange is a client-credentials style exchange with a JSON body, not a standard OAuth 2.0 token endpoint (no grant_type is documented). Scopes are fixed on the key at creation.
  refresh_url: https://api.external.owny.com/v1/auth/refresh
  revoke_url: https://api.external.owny.com/v1/auth/revoke
  scheme: bearer
  token_lifetime: Access-token lifetime in seconds (30 minutes) -- expiresIn 1800
  token_url: https://api.external.owny.com/v1/auth/token
  type: http
slug: owny-authentication
source_filename: owny-authentication.yml
source_heading: Authentication Profile
source_url: https://developers.owny.com/concepts/authorization/
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://developers.owny.com/concepts/authorization/\nsources:\n- https://developers.owny.com/concepts/authorization/\n- https://developers.owny.com/get-started/quickstart/\n- https://developers.owny.com/get-started/api-basics/\ndescription: The OWNY External API uses short-lived Bearer access tokens paired with refresh tokens. Owny provisions a clientId (UUID, one per environment) and clientSecret per integration; the client exchanges them in a JSON body at POST /v1/auth/token for a 30-minute access token and a rotating refresh token. API keys are issued to the account you act as in the Owny portal (Settings -> API Keys), not to the person who creates them.\nschemes:\n- type: http\n  scheme: bearer\n  name: Bearer access token\n  in: header\n  header: Authorization\n  evidence: The Owny External API uses short-lived Bearer access tokens paired with refresh tokens.\n  token_url: https://api.external.owny.com/v1/auth/token\n\
  \  refresh_url: https://api.external.owny.com/v1/auth/refresh\n  revoke_url: https://api.external.owny.com/v1/auth/revoke\n  token_lifetime: Access-token lifetime in seconds (30 minutes) -- expiresIn 1800\n  credential_exchange: 'POST /v1/auth/token with a JSON body { \"clientId\", \"clientSecret\" }; returns accessToken, refreshToken, tokenType (always Bearer), expiresIn, scope'\n  how_to_obtain: API credentials (clientId and clientSecret) provided by your Owny account manager; create or rotate keys under Settings -> API Keys in the Owny portal.\n  note: The token exchange is a client-credentials style exchange with a JSON body, not a standard OAuth 2.0 token endpoint (no grant_type is documented). Scopes are fixed on the key at creation.\nparallel_sessions: A single client may hold several valid access-token sessions at once (e.g. multiple servers). Issuing or refreshing a token does not invalidate other live sessions.\nauthorization_layers:\n- Scopes -- granted at token issuance\n-\
  \ Account permissions -- which specific accounts your client may operate on, configured by Owny\niso20022_channel:\n  note: The ISO 20022 HTTPS endpoint uses the same Bearer token; production requires payload encryption (JWE AES-256-GCM), optional in sandbox.\n  docs: https://developers.owny.com/iso20022/testing/\ndocs: https://developers.owny.com/concepts/authorization/\n"
source_yaml_url: https://artifacts.apis.io/owny/authentication/owny-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Banking
- Payments
- Cross-Border Payments
- USD Clearing
- Wire Transfers
- ISO 20022
- Foreign Exchange
- Compliance
- Fintech
---
