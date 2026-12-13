---
anonymous_access: false
api_key_in: []
api_specs:
- filename: kovapdf-com-account-api-openapi.yml
  format: yaml
  label: KovaPDF Account API
  slug: kovapdf-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-account-api-openapi.yml
- filename: kovapdf-com-files-and-jobs-api-openapi.yml
  format: yaml
  label: KovaPDF Files and jobs API
  slug: kovapdf-com-files-and-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-files-and-jobs-api-openapi.yml
- filename: kovapdf-com-signature-requests-api-openapi.yml
  format: yaml
  label: KovaPDF Signature requests API
  slug: kovapdf-com-signature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-signature-requests-api-openapi.yml
- filename: kovapdf-com-signatures-api-openapi.yml
  format: yaml
  label: KovaPDF Signatures API
  slug: kovapdf-com-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-signatures-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: KovaPDF Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: KovaPDF secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: KovaPDF
provider_slug: kovapdf-com
scheme_count: 2
schemes:
- bearerFormat: kova_test_... or kova_live_...
  description: 'An API key from your dashboard: kova_test_ for the free test, kova_live_ once API access is on. Scopes are listed on each operation.'
  name: apiKey
  scheme: bearer
  sources:
  - openapi/kovapdf-com-openapi.json
  type: http
- description: 'Connect with KovaPDF: an app asks the person to connect their account (authorization code with PKCE S256). The token acts as the person, with the same limits as their account on the website.'
  flows:
  - authorizationUrl: https://api.kovapdf.com/oauth/authorize
    flow: authorizationCode
    scopes: 4
    tokenUrl: https://api.kovapdf.com/oauth/token
  name: connect
  sources:
  - openapi/kovapdf-com-openapi.json
  type: oauth2
slug: kovapdf-com-authentication
source_filename: kovapdf-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/kovapdf-com-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: apiKey\n  type: http\n  scheme: bearer\n  bearerFormat: kova_test_... or kova_live_...\n  description: 'An API key from your dashboard: kova_test_ for the free test, kova_live_ once\n    API access is on. Scopes are listed on each operation.'\n  sources:\n  - openapi/kovapdf-com-openapi.json\n- name: connect\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://api.kovapdf.com/oauth/authorize\n    tokenUrl: https://api.kovapdf.com/oauth/token\n    scopes: 4\n  description: 'Connect with KovaPDF: an app asks the person to connect their account (authorization\n    code with PKCE S256). The token acts as the person, with the same limits as their account\n    on the website.'\n  sources:\n  - openapi/kovapdf-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/kovapdf-com/authentication/kovapdf-com-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- PDF
- Tools
- Signature
- Documents
---
