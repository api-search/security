---
anonymous_access: false
api_key_in: []
api_specs:
- filename: validifi-connect-api-openapi.yml
  format: yaml
  label: ValidiFI CONNECT API
  slug: validifi-connect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-connect-api-openapi.yml
- filename: validifi-customer-api-openapi.yml
  format: yaml
  label: ValidiFI Customer API
  slug: validifi-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-customer-api-openapi.yml
- filename: validifi-getting-started-api-openapi.yml
  format: yaml
  label: ValidiFI Getting Started API
  slug: validifi-getting-started-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-getting-started-api-openapi.yml
- filename: validifi-insights-api-openapi.yml
  format: yaml
  label: ValidiFI INSIGHTS API
  slug: validifi-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-insights-api-openapi.yml
- filename: validifi-reports-api-openapi.yml
  format: yaml
  label: ValidiFI Reports API
  slug: validifi-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-reports-api-openapi.yml
- filename: validifi-riskservices-api-openapi.yml
  format: yaml
  label: ValidiFI Risk Services API
  slug: validifi-riskservices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-riskservices-api-openapi.yml
- filename: validifi-vconnect-api-openapi.yml
  format: yaml
  label: ValidiFI V Connect API
  slug: validifi-vconnect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/validifi/openapi/validifi-vconnect-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: ValidiFI Authentication
name_suffix: Authentication
oauth_flows: []
overview: ValidiFI secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: ValidiFI
provider_slug: validifi
scheme_count: 2
schemes:
- bearerFormat: JWT
  caching_guidance: cache the token and use it for every call to our server until it expires
  credentials: clientId and clientSecret
  description: Enter JWT Bearer token **_only_**
  docs_quote: The first step to interacting with our API is to obtain a BEARER token. To do this,you will need your clientId and clientSecret Credentials are available in the API section of the web portal. Your token will expire 20 minutes from creation (time frame subject to change) .
  name: bearer
  scheme: bearer
  sources:
  - openapi/validifi-openapi.yml
  token_endpoint: POST /v4/token (operationId Token)
  token_lifetime: 20 minutes (stated as subject to change); the response carries expiresOn
  type: http
- description: POST /v4/CONNECT/session does not take an Authorization header; the CONNECT ClientId and ClientSecret (different from the API credentials) are supplied in the request body.
  docs_quote: This endpoint does not require an Authorization header. Supply the CONNECT ClientId and ClientSecret (different from your API credentials) in the body.
  name: connect-session-credentials
  type: body-credentials
slug: validifi-authentication
source_filename: validifi-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://apidocs.ribbit.ai/\ndocs: https://apidocs.ribbit.ai/\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: Enter JWT Bearer token **_only_**\n  sources:\n  - openapi/validifi-openapi.yml\n  token_endpoint: POST /v4/token (operationId Token)\n  credentials: clientId and clientSecret\n  docs_quote: \"The first step to interacting with our API is to obtain a BEARER token. To do this,you will need your clientId and clientSecret Credentials are available in the API section of the web portal. Your token will expire 20 minutes from creation (time frame subject to change) .\"\n  token_lifetime: 20 minutes (stated as subject to change); the response carries expiresOn\n  caching_guidance: \"cache the token and use it for every call to our server until it expires\"\n- name: connect-session-credentials\n  type: body-credentials\n  description: POST /v4/CONNECT/session\
  \ does not take an Authorization header; the CONNECT ClientId and ClientSecret (different from the API credentials) are supplied in the request body.\n  docs_quote: \"This endpoint does not require an Authorization header. Supply the CONNECT ClientId and ClientSecret (different from your API credentials) in the body.\"\nnetwork_controls:\n  ip_allowlist: required in production, not in sandbox\n  docs_quote: \"The public IP address that is calling our API must be added to the white-list in production, or else you will receive an Unauthorized response from the API. This is not a requirement for testing in our sandbox environment.\"\nnote: Docs were read from the provider's ReDoc reference (apidocs.ribbit.ai), whose prose lives in the OpenAPI tag and operation descriptions (openapi/_original/validifi-apidocs-ribbit-openapi.json). No token endpoint was called.\n"
source_yaml_url: https://artifacts.apis.io/validifi/authentication/validifi-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- Financial Services
- Fintech
- Bank Account Verification
- Fraud Prevention
- Payments
- Alternative Data
- Risk Management
---
