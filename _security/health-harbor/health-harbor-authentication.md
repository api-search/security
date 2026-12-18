---
anonymous_access: false
api_key_in: []
api_specs:
- filename: health-harbor-amba-api-openapi.yml
  format: yaml
  label: Health Harbor Amba API
  slug: health-harbor-amba-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-amba-api-openapi.yml
- filename: health-harbor-auth-api-openapi.yml
  format: yaml
  label: Health Harbor Auth API
  slug: health-harbor-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-auth-api-openapi.yml
- filename: health-harbor-bcbs-lookup-api-openapi.yml
  format: yaml
  label: Health Harbor Bcbs Lookup API
  slug: health-harbor-bcbs-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-bcbs-lookup-api-openapi.yml
- filename: health-harbor-continuous-copilot-api-openapi.yml
  format: yaml
  label: Health Harbor Continuous Copilot API
  slug: health-harbor-continuous-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-continuous-copilot-api-openapi.yml
- filename: health-harbor-copilot-api-openapi.yml
  format: yaml
  label: Health Harbor Copilot API
  slug: health-harbor-copilot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-copilot-api-openapi.yml
- filename: health-harbor-debug-api-openapi.yml
  format: yaml
  label: Health Harbor Debug API
  slug: health-harbor-debug-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-debug-api-openapi.yml
- filename: health-harbor-demo-api-openapi.yml
  format: yaml
  label: Health Harbor Demo API
  slug: health-harbor-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-demo-api-openapi.yml
- filename: health-harbor-dental-api-openapi.yml
  format: yaml
  label: Health Harbor Dental API
  slug: health-harbor-dental-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-dental-api-openapi.yml
- filename: health-harbor-health-harbor-api-openapi.yml
  format: yaml
  label: Health Harbor Health Harbor API
  slug: health-harbor-health-harbor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-health-harbor-api-openapi.yml
- filename: health-harbor-inbound-calls-api-openapi.yml
  format: yaml
  label: Health Harbor Inbound Calls API
  slug: health-harbor-inbound-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-inbound-calls-api-openapi.yml
- filename: health-harbor-manual-calls-api-openapi.yml
  format: yaml
  label: Health Harbor Manual Calls API
  slug: health-harbor-manual-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-manual-calls-api-openapi.yml
- filename: health-harbor-medical-api-openapi.yml
  format: yaml
  label: Health Harbor Medical API
  slug: health-harbor-medical-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-medical-api-openapi.yml
- filename: health-harbor-mental-health-api-openapi.yml
  format: yaml
  label: Health Harbor Mental Health API
  slug: health-harbor-mental-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-mental-health-api-openapi.yml
- filename: health-harbor-patient-calls-api-openapi.yml
  format: yaml
  label: Health Harbor Patient Calls API
  slug: health-harbor-patient-calls-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-patient-calls-api-openapi.yml
- filename: health-harbor-post-transfer-callback-api-openapi.yml
  format: yaml
  label: Health Harbor Post Transfer Callback API
  slug: health-harbor-post-transfer-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-post-transfer-callback-api-openapi.yml
- filename: health-harbor-pricing-api-openapi.yml
  format: yaml
  label: Health Harbor Pricing API
  slug: health-harbor-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-pricing-api-openapi.yml
- filename: health-harbor-product-api-openapi.yml
  format: yaml
  label: Health Harbor Product API
  slug: health-harbor-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-product-api-openapi.yml
- filename: health-harbor-recording-callback-api-openapi.yml
  format: yaml
  label: Health Harbor Recording Callback API
  slug: health-harbor-recording-callback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-recording-callback-api-openapi.yml
- filename: health-harbor-security-api-openapi.yml
  format: yaml
  label: Health Harbor Security API
  slug: health-harbor-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-security-api-openapi.yml
- filename: health-harbor-subscription-api-openapi.yml
  format: yaml
  label: Health Harbor Subscription API
  slug: health-harbor-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-subscription-api-openapi.yml
- filename: health-harbor-transcript-api-openapi.yml
  format: yaml
  label: Health Harbor Transcript API
  slug: health-harbor-transcript-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-transcript-api-openapi.yml
- filename: health-harbor-transcripts-api-openapi.yml
  format: yaml
  label: Health Harbor Transcripts API
  slug: health-harbor-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/health-harbor/openapi/health-harbor-transcripts-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Health Harbor Authentication
name_suffix: Authentication
oauth_flows:
- password
overview: Health Harbor secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the password flow(s).
provider_name: Health Harbor
provider_slug: health-harbor
scheme_count: 2
schemes:
- description: 'POST username and password as form data to /api/v0/auth/token; the response carries access_token and token_type "bearer", sent as "Authorization: Bearer <token>". The docs state "We recommend using OAuth2".'
  flows:
  - flow: password
    scopes: 0
    tokenUrl: https://healthharbor.co/api/v0/auth/token
  name: OAuth2PasswordBearer
  sources:
  - openapi/health-harbor-openapi.yml
  - openapi/health-harbor-sandbox-openapi.yml
  - https://docs.healthharbor.co/authentication
  token_lifetime_text: Our access tokens are valid for one day, please regenerate access tokens as needed.
  token_type: bearer
  type: oauth2
- description: Authorization header carrying the Project ID and API Key as username and password ("curl -u yourusername:yourpassword"). Credentials are issued by the Health Harbor team (Slack or email).
  name: HTTPBasic
  scheme: basic
  sources:
  - openapi/health-harbor-openapi.yml
  - openapi/health-harbor-sandbox-openapi.yml
  - https://docs.healthharbor.co/authentication
  type: http
slug: health-harbor-authentication
source_filename: health-harbor-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://docs.healthharbor.co/authentication\ndocs: https://docs.healthharbor.co/authentication\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - password\n  recommended: oauth2\nschemes:\n- name: OAuth2PasswordBearer\n  type: oauth2\n  flows:\n  - flow: password\n    tokenUrl: https://healthharbor.co/api/v0/auth/token\n    scopes: 0\n  token_type: bearer\n  token_lifetime_text: Our access tokens are valid for one day, please regenerate access tokens as needed.\n  description: 'POST username and password as form data to /api/v0/auth/token; the response carries access_token and token_type\n    \"bearer\", sent as \"Authorization: Bearer <token>\". The docs state \"We recommend using OAuth2\".'\n  sources:\n  - openapi/health-harbor-openapi.yml\n  - openapi/health-harbor-sandbox-openapi.yml\n  - https://docs.healthharbor.co/authentication\n- name: HTTPBasic\n  type: http\n  scheme: basic\n  description: Authorization\
  \ header carrying the Project ID and API Key as username and password (\"curl -u yourusername:yourpassword\").\n    Credentials are issued by the Health Harbor team (Slack or email).\n  sources:\n  - openapi/health-harbor-openapi.yml\n  - openapi/health-harbor-sandbox-openapi.yml\n  - https://docs.healthharbor.co/authentication\ncredential_provisioning: Credentials \"should have been provided to you by the Health Harbor team\"; there is no self-serve\n  key issuance documented.\nwebhook_signing:\n  header: X-HealthHarbor-Signature\n  algorithm: HMAC-SHA256\n  secret: provided by Health Harbor on request\n  source: https://docs.healthharbor.co/webhooks\nnote: The spec also declares a LoginManager oauth2 scheme (tokenUrl /login?provider=google) used by the web app's internal\n  routes, not described in the developer docs.\n"
source_yaml_url: https://artifacts.apis.io/health-harbor/authentication/health-harbor-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Healthcare
- Health Insurance
- Benefits Verification
- Prior Authorization
- Voice AI
- Artificial Intelligence
- Revenue Cycle Management
---
