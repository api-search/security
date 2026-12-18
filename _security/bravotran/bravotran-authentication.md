---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: bravotran-authentication-api-openapi.yml
  format: yaml
  label: BravoTran Authentication API
  slug: bravotran-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-authentication-api-openapi.yml
- filename: bravotran-events-api-openapi.yml
  format: yaml
  label: BravoTran Events API
  slug: bravotran-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-events-api-openapi.yml
- filename: bravotran-jobs-api-openapi.yml
  format: yaml
  label: BravoTran Jobs API
  slug: bravotran-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-jobs-api-openapi.yml
- filename: bravotran-orgs-api-openapi.yml
  format: yaml
  label: BravoTran Orgs API
  slug: bravotran-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-orgs-api-openapi.yml
- filename: bravotran-outbound-payables-invoices-api-openapi.yml
  format: yaml
  label: BravoTran Outbound Payables Invoices API
  slug: bravotran-outbound-payables-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-outbound-payables-invoices-api-openapi.yml
- filename: bravotran-payables-invoices-api-openapi.yml
  format: yaml
  label: BravoTran Payables Invoices API
  slug: bravotran-payables-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-payables-invoices-api-openapi.yml
- filename: bravotran-supporting-data-api-openapi.yml
  format: yaml
  label: BravoTran Supporting Data API
  slug: bravotran-supporting-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bravotran/openapi/bravotran-supporting-data-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 5
method: searched
name: BravoTran Authentication
name_suffix: Authentication
oauth_flows:
- clientCredentials
overview: BravoTran secures its APIs with apiKey, http, and oauth2 across 5 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the clientCredentials flow(s).
provider_name: BravoTran
provider_slug: bravotran
scheme_count: 5
schemes:
- description: BravoTran issues an API token for each account, sent in the Authorization header.
  direction: partner-to-bravotran
  format: Token token=<token>
  in: header
  name: Token-Auth-BravoTran
  parameter: Authorization
  type: apiKey
- description: The same per-account API token sent in an x-api-key header.
  direction: partner-to-bravotran
  in: header
  name: X-API-Key-BravoTran
  parameter: x-api-key
  type: apiKey
- client_authentication:
  - description: Client ID and secret via HTTP Basic (form-URL-encoded then base64, RFC 6749 §2.3.1) or as client_id/client_secret form fields, not both. Credentials in the query string are rejected. The secret is shown only once; a replaced secret stops working immediately.
    method: client_secret_basic / client_secret_post
  - description: JWT signed with RS256 (RFC 7523), sent as client_assertion with client_assertion_type urn:ietf:params:oauth:client-assertion-type:jwt-bearer; aud must be exactly https://api.bravotran.com/oauth/token; exp no more than 7 days after iat. BravoTran signs the partner CSR and returns a certificate valid for one year.
    method: private_key_jwt
  direction: partner-to-bravotran
  flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://api.bravotran.com/oauth/token
  name: OAuth2.0-BravoTran
  refresh_tokens: false
  token_lifetime: Access tokens expire after expires_in seconds (3600 unless agreed otherwise).
  type: oauth2
- description: BravoTran requests a token from the partner token URL with grant_type=client_credentials and client_id/client_secret as form fields, expects a JSON access_token, and sends it as a Bearer token.
  direction: bravotran-to-partner
  flows:
  - flow: clientCredentials
    scopes: 0
    tokenUrl: https://api.yourserver.com/oauth/token
  name: OAuth2.0-Partner
  type: oauth2
- description: A static token sent by BravoTran as Authorization Bearer <token>.
  direction: bravotran-to-partner
  name: Bearer-Token-Partner
  scheme: bearer
  type: http
slug: bravotran-authentication
source_filename: bravotran-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: searched\nsource: https://apidocs.bravotran.com/openapi\ndocs: https://apidocs.bravotran.com/openapi\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\n  oauth2_flows:\n  - clientCredentials\n  note: Each direction of communication uses one authentication method, agreed during onboarding. Credentials are issued by BravoTran during onboarding (no self-serve signup is documented).\nschemes:\n- name: Token-Auth-BravoTran\n  direction: partner-to-bravotran\n  type: apiKey\n  in: header\n  parameter: Authorization\n  format: Token token=<token>\n  description: BravoTran issues an API token for each account, sent in the Authorization header.\n- name: X-API-Key-BravoTran\n  direction: partner-to-bravotran\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: The same per-account API token sent in an x-api-key header.\n- name: OAuth2.0-BravoTran\n  direction: partner-to-bravotran\n  type: oauth2\n  flows:\n\
  \  - flow: clientCredentials\n    tokenUrl: https://api.bravotran.com/oauth/token\n    scopes: 0\n  token_lifetime: Access tokens expire after expires_in seconds (3600 unless agreed otherwise).\n  refresh_tokens: false\n  client_authentication:\n  - method: client_secret_basic / client_secret_post\n    description: Client ID and secret via HTTP Basic (form-URL-encoded then base64, RFC 6749 §2.3.1) or as client_id/client_secret form fields, not both. Credentials in the query string are rejected. The secret is shown only once; a replaced secret stops working immediately.\n  - method: private_key_jwt\n    description: 'JWT signed with RS256 (RFC 7523), sent as client_assertion with client_assertion_type urn:ietf:params:oauth:client-assertion-type:jwt-bearer; aud must be exactly https://api.bravotran.com/oauth/token; exp no more than 7 days after iat. BravoTran signs the partner CSR and returns a certificate valid for one year.'\n- name: OAuth2.0-Partner\n  direction: bravotran-to-partner\n\
  \  type: oauth2\n  flows:\n  - flow: clientCredentials\n    tokenUrl: https://api.yourserver.com/oauth/token\n    scopes: 0\n  description: BravoTran requests a token from the partner token URL with grant_type=client_credentials and client_id/client_secret as form fields, expects a JSON access_token, and sends it as a Bearer token.\n- name: Bearer-Token-Partner\n  direction: bravotran-to-partner\n  type: http\n  scheme: bearer\n  description: A static token sent by BravoTran as Authorization Bearer <token>.\n"
source_yaml_url: https://artifacts.apis.io/bravotran/authentication/bravotran-authentication.yml
summary_line: apiKey/http/oauth2 · 5 schemes
tags:
- Company
- Freight Forwarding
- Logistics
- Accounts Payable
- Accounts Receivable
- Cash Application
- Invoice Automation
- Finance Automation
---
