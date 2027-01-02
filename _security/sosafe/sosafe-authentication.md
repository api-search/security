---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: sosafe-analytics-api-openapi.yml
  format: yaml
  label: SoSafe Analytics API
  slug: sosafe-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-analytics-api-openapi.yml
- filename: sosafe-authentication-api-openapi.yml
  format: yaml
  label: SoSafe Authentication API
  slug: sosafe-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-authentication-api-openapi.yml
- filename: sosafe-elearning-campaigns-api-openapi.yml
  format: yaml
  label: SoSafe eLearning Campaigns API
  slug: sosafe-elearning-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-elearning-campaigns-api-openapi.yml
- filename: sosafe-learning-api-openapi.yml
  format: yaml
  label: SoSafe Learning API
  slug: sosafe-learning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-learning-api-openapi.yml
- filename: sosafe-phishing-simulation-api-openapi.yml
  format: yaml
  label: SoSafe Phishing simulation API
  slug: sosafe-phishing-simulation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-phishing-simulation-api-openapi.yml
- filename: sosafe-users-api-openapi.yml
  format: yaml
  label: SoSafe Users API
  slug: sosafe-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sosafe/openapi/sosafe-users-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SoSafe Authentication
name_suffix: Authentication
oauth_flows: []
overview: SoSafe secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: SoSafe
provider_slug: sosafe
scheme_count: 2
schemes:
- description: 'Generated in the SoSafe Manager (API Key Management page). Docs: ''This key is used to request session tokens but not for direct API access. Make sure to select appropriate scopes depending on which API requests you intend to use later.'' Used only on POST /v1/auth/login (operationId sosafeApiLogin).'
  in: header
  name: api_key
  parameter: x-api-key
  sources:
  - openapi/sosafe-openapi.yml
  - https://support.sosafe.de/hc/en-us/articles/38451700092061-SoSafe-API
  type: apiKey
- bearerFormat: JWT
  description: 'Short-lived JWT session token returned by /v1/auth/login (AuthResponse: accessToken, tokenType, expiresIn in seconds; spec example 3600). Sent as ''Authorization: Bearer <jwt>''. Docs: ''Once expired, use the API key again to obtain a new JWT session token.'' API requests must be made over HTTPS.'
  name: bearer
  scheme: bearer
  sources:
  - openapi/sosafe-openapi.yml
  - https://support.sosafe.de/hc/en-us/articles/38451700092061-SoSafe-API
  type: http
slug: sosafe-authentication
source_filename: sosafe-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://support.sosafe.de/hc/en-us/articles/38451700092061-SoSafe-API\ndocs: https://support.sosafe.de/hc/en-us/articles/38451700092061-SoSafe-API\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\n  flow: API key exchanged for short-lived JWT bearer token\nschemes:\n- name: api_key\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: \"Generated in the SoSafe Manager (API Key Management page). Docs: 'This key is used to request session tokens but not for direct API access. Make sure to select appropriate scopes depending on which API requests you intend to use later.' Used only on POST /v1/auth/login (operationId sosafeApiLogin).\"\n  sources:\n  - openapi/sosafe-openapi.yml\n  - https://support.sosafe.de/hc/en-us/articles/38451700092061-SoSafe-API\n- name: bearer\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: \"Short-lived JWT session token returned by /v1/auth/login\
  \ (AuthResponse: accessToken, tokenType, expiresIn in seconds; spec example 3600). Sent as 'Authorization: Bearer <jwt>'. Docs: 'Once expired, use the API key again to obtain a new JWT session token.' API requests must be made over HTTPS.\"\n  sources:\n  - openapi/sosafe-openapi.yml\n  - https://support.sosafe.de/hc/en-us/articles/38451700092061-SoSafe-API\nscopes_note: The docs say API keys carry scopes chosen at creation in the Manager, but publish no list of scope names; no oauth2 securityScheme exists.\nsecurity_guidance:\n- Limit access to the key management area and the created keys to just a few employees\n- Do not hardcode API keys into your codebase or check them into code repositories\n- Choose scopes appropriately\n- Have a key rotation process in place\n- Remove unneeded keys as soon as possible\n"
source_yaml_url: https://artifacts.apis.io/sosafe/authentication/sosafe-authentication.yml
summary_line: apiKey/http · 2 schemes
tags:
- Company
- Cybersecurity
- Security Awareness
- Human Risk Management
- Phishing Simulation
- E-Learning
- Germany
---
