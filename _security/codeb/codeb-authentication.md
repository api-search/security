---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: codeb-bridge-health-api-openapi.yml
  format: yaml
  label: CodeB Bridge Health API
  slug: codeb-bridge-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-bridge-health-api-openapi.yml
- filename: codeb-chat-api-openapi.yml
  format: yaml
  label: CodeB Chat API
  slug: codeb-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-api-openapi.yml
- filename: codeb-chat-email-api-openapi.yml
  format: yaml
  label: CodeB Chat Email API
  slug: codeb-chat-email-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-email-api-openapi.yml
- filename: codeb-chat-widget-api-openapi.yml
  format: yaml
  label: CodeB Chat Widget API
  slug: codeb-chat-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-chat-widget-api-openapi.yml
- filename: codeb-csc-rqes-api-openapi.yml
  format: yaml
  label: CodeB Csc Rqes API
  slug: codeb-csc-rqes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-csc-rqes-api-openapi.yml
- filename: codeb-eu-wallet-issuer-api-openapi.yml
  format: yaml
  label: CodeB Eu Wallet Issuer API
  slug: codeb-eu-wallet-issuer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-eu-wallet-issuer-api-openapi.yml
- filename: codeb-eu-wallet-verifier-api-openapi.yml
  format: yaml
  label: CodeB Eu Wallet Verifier API
  slug: codeb-eu-wallet-verifier-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-eu-wallet-verifier-api-openapi.yml
- filename: codeb-lotl-api-openapi.yml
  format: yaml
  label: CodeB Lotl API
  slug: codeb-lotl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-lotl-api-openapi.yml
- filename: codeb-network-access-api-openapi.yml
  format: yaml
  label: CodeB Network Access API
  slug: codeb-network-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-network-access-api-openapi.yml
- filename: codeb-oidc-federation-api-openapi.yml
  format: yaml
  label: CodeB Oidc Federation API
  slug: codeb-oidc-federation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-oidc-federation-api-openapi.yml
- filename: codeb-oidc-op-api-openapi.yml
  format: yaml
  label: CodeB Oidc Op API
  slug: codeb-oidc-op-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-oidc-op-api-openapi.yml
- filename: codeb-pms-api-openapi.yml
  format: yaml
  label: CodeB Pms API
  slug: codeb-pms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-pms-api-openapi.yml
- filename: codeb-rp-cert-api-openapi.yml
  format: yaml
  label: CodeB Rp Cert API
  slug: codeb-rp-cert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-rp-cert-api-openapi.yml
- filename: codeb-signaling-api-openapi.yml
  format: yaml
  label: CodeB Signaling API
  slug: codeb-signaling-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-signaling-api-openapi.yml
- filename: codeb-sip-admin-api-openapi.yml
  format: yaml
  label: CodeB Sip Admin API
  slug: codeb-sip-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-sip-admin-api-openapi.yml
- filename: codeb-v1-rest-api-openapi.yml
  format: yaml
  label: CodeB V1 Rest API
  slug: codeb-v1-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-v1-rest-api-openapi.yml
- filename: codeb-well-known-api-openapi.yml
  format: yaml
  label: CodeB Well Known API
  slug: codeb-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeb/openapi/codeb-well-known-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: derived
name: CodeB Authentication
name_suffix: Authentication
oauth_flows: []
overview: CodeB secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: CodeB
provider_slug: codeb
scheme_count: 3
schemes:
- bearerFormat: opaque
  description: CSC v2 service access token (scope=service) from POST /csc/rqes/oauth2/token. Valid 1 hour. Lists and describes the signed-in user's signing credential.
  name: cscServiceToken
  scheme: bearer
  sources:
  - openapi/codeb-openapi.json
  type: http
- description: OAuth client authentication (client_secret_basic). client_secret_post (client_id + client_secret form fields) is accepted as well. Clients are registered per tenant by the operator.
  name: cscClientBasic
  scheme: basic
  sources:
  - openapi/codeb-openapi.json
  type: http
- description: Hex(HMAC-SHA256(WebPhone:AdminSharedSecret, bucketName + '|' + Host)). Bucket name is documented per-endpoint. This scheme is designed for machine-to-machine admin automation (CI, cron, back-office scripts) where OIDC bearer flow isn't practical.
  in: header
  name: hmacAdmin
  parameter: X-CodeB-Admin-Signature
  sources:
  - openapi/codeb-openapi.json
  type: apiKey
slug: codeb-authentication
source_filename: codeb-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: derived\nsource: openapi/codeb-openapi.json\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - header\nschemes:\n- name: cscServiceToken\n  type: http\n  scheme: bearer\n  bearerFormat: opaque\n  description: CSC v2 service access token (scope=service) from POST /csc/rqes/oauth2/token.\n    Valid 1 hour. Lists and describes the signed-in user's signing credential.\n  sources:\n  - openapi/codeb-openapi.json\n- name: cscClientBasic\n  type: http\n  scheme: basic\n  description: OAuth client authentication (client_secret_basic). client_secret_post (client_id\n    + client_secret form fields) is accepted as well. Clients are registered per tenant by the\n    operator.\n  sources:\n  - openapi/codeb-openapi.json\n- name: hmacAdmin\n  type: apiKey\n  in: header\n  parameter: X-CodeB-Admin-Signature\n  description: Hex(HMAC-SHA256(WebPhone:AdminSharedSecret, bucketName + '|' + Host)). Bucket\n    name is documented per-endpoint. This scheme\
  \ is designed for machine-to-machine admin automation\n    (CI, cron, back-office scripts) where OIDC bearer flow isn't practical.\n  sources:\n  - openapi/codeb-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/codeb/authentication/codeb-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Identity
- Security
- WebRTC
- On-Premises
- MFA
---
