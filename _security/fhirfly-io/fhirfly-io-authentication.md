---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: fhirfly-io-claims-api-openapi.yml
  format: yaml
  label: FHIRfly Claims API
  slug: fhirfly-io-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-claims-api-openapi.yml
- filename: fhirfly-io-connectivity-api-openapi.yml
  format: yaml
  label: FHIRfly Connectivity API
  slug: fhirfly-io-connectivity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-connectivity-api-openapi.yml
- filename: fhirfly-io-cvx-api-openapi.yml
  format: yaml
  label: FHIRfly CVX API
  slug: fhirfly-io-cvx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-cvx-api-openapi.yml
- filename: fhirfly-io-ddi-api-openapi.yml
  format: yaml
  label: FHIRfly DDI API
  slug: fhirfly-io-ddi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-ddi-api-openapi.yml
- filename: fhirfly-io-dm-d-api-openapi.yml
  format: yaml
  label: FHIRfly Dm+d API
  slug: fhirfly-io-dm-d-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-dm-d-api-openapi.yml
- filename: fhirfly-io-fda-labels-api-openapi.yml
  format: yaml
  label: FHIRfly FDA Labels API
  slug: fhirfly-io-fda-labels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-fda-labels-api-openapi.yml
- filename: fhirfly-io-hcc-api-openapi.yml
  format: yaml
  label: FHIRfly HCC API
  slug: fhirfly-io-hcc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-hcc-api-openapi.yml
- filename: fhirfly-io-icd-10-api-openapi.yml
  format: yaml
  label: FHIRfly ICD 10 API
  slug: fhirfly-io-icd-10-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-icd-10-api-openapi.yml
- filename: fhirfly-io-loinc-api-openapi.yml
  format: yaml
  label: FHIRfly LOINC API
  slug: fhirfly-io-loinc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-loinc-api-openapi.yml
- filename: fhirfly-io-mvx-api-openapi.yml
  format: yaml
  label: FHIRfly MVX API
  slug: fhirfly-io-mvx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-mvx-api-openapi.yml
- filename: fhirfly-io-ndc-api-openapi.yml
  format: yaml
  label: FHIRfly NDC API
  slug: fhirfly-io-ndc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-ndc-api-openapi.yml
- filename: fhirfly-io-npi-api-openapi.yml
  format: yaml
  label: FHIRfly NPI API
  slug: fhirfly-io-npi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-npi-api-openapi.yml
- filename: fhirfly-io-opcs-4-api-openapi.yml
  format: yaml
  label: FHIRfly OPCS 4 API
  slug: fhirfly-io-opcs-4-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-opcs-4-api-openapi.yml
- filename: fhirfly-io-rxnorm-api-openapi.yml
  format: yaml
  label: FHIRfly Rx Norm API
  slug: fhirfly-io-rxnorm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-rxnorm-api-openapi.yml
- filename: fhirfly-io-search-api-openapi.yml
  format: yaml
  label: FHIRfly Search API
  slug: fhirfly-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-search-api-openapi.yml
- filename: fhirfly-io-sma-api-openapi.yml
  format: yaml
  label: FHIRfly SMA API
  slug: fhirfly-io-sma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-sma-api-openapi.yml
- filename: fhirfly-io-snomed-ct-api-openapi.yml
  format: yaml
  label: FHIRfly SNOMED CT API
  slug: fhirfly-io-snomed-ct-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fhirfly-io/openapi/fhirfly-io-snomed-ct-api-openapi.yml
auth_types:
- apiKey
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: FHIRfly Authentication
name_suffix: Authentication
oauth_flows: []
overview: FHIRfly secures its APIs with apiKey, http, and oauth2 across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: FHIRfly
provider_slug: fhirfly-io
scheme_count: 3
schemes:
- bearerFormat: JWT
  description: OAuth2 access token from FHIRfly
  name: bearerAuth
  note: 'OAuth2 client credentials: access tokens expire after 10 minutes, no refresh tokens; token URL https://api.fhirfly.io/oauth2/token (per docs).'
  scheme: bearer
  sources:
  - openapi/fhirfly-io-openapi.yml
  type: http
- description: API key from FHIRfly dashboard
  in: header
  name: apiKeyAuth
  parameter: x-api-key
  sources:
  - openapi/fhirfly-io-openapi.yml
  type: apiKey
- description: Documented in the authentication docs (client credentials) and advertised by https://api.fhirfly.io/.well-known/oauth-authorization-server (authorization_code + PKCE S256, dynamic client registration at /oauth2/register) for the hosted MCP connector sign-in.
  flows:
    authorizationCode:
      authorizationUrl: https://api.fhirfly.io/oauth2/authorize
      pkce: S256
      tokenUrl: https://api.fhirfly.io/oauth2/token
    clientCredentials:
      tokenUrl: https://api.fhirfly.io/oauth2/token
  name: oauth2
  sources:
  - https://fhirfly.io/docs/getting-started/authentication
  - https://api.fhirfly.io/.well-known/oauth-authorization-server
  type: oauth2
slug: fhirfly-io-authentication
source_filename: fhirfly-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://fhirfly.io/docs/getting-started/authentication\nsummary:\n  types:\n  - apiKey\n  - http\n  - oauth2\n  api_key_in:\n  - header\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  description: OAuth2 access token from FHIRfly\n  sources:\n  - openapi/fhirfly-io-openapi.yml\n  note: 'OAuth2 client credentials: access tokens expire after 10 minutes, no refresh tokens; token URL https://api.fhirfly.io/oauth2/token (per docs).'\n- name: apiKeyAuth\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: API key from FHIRfly dashboard\n  sources:\n  - openapi/fhirfly-io-openapi.yml\n- name: oauth2\n  type: oauth2\n  flows:\n    clientCredentials:\n      tokenUrl: https://api.fhirfly.io/oauth2/token\n    authorizationCode:\n      authorizationUrl: https://api.fhirfly.io/oauth2/authorize\n      tokenUrl: https://api.fhirfly.io/oauth2/token\n      pkce: S256\n  description: Documented\
  \ in the authentication docs (client credentials) and advertised by https://api.fhirfly.io/.well-known/oauth-authorization-server (authorization_code + PKCE S256, dynamic client registration at /oauth2/register) for the hosted MCP connector sign-in.\n  sources:\n  - https://fhirfly.io/docs/getting-started/authentication\n  - https://api.fhirfly.io/.well-known/oauth-authorization-server\ndocs: https://fhirfly.io/docs/getting-started/authentication\nkey_format:\n  production: ffly_sk_live_...\n  test: ffly_sk_test_...\n  source: https://fhirfly.io/docs/getting-started/authentication\n"
source_yaml_url: https://artifacts.apis.io/fhirfly-io/authentication/fhirfly-io-authentication.yml
summary_line: apiKey/http/oauth2 · 3 schemes
tags:
- Company
- Healthcare
- Clinical Terminology
- Drug Data
- Medical Coding
- FHIR
- MCP
- Reference Data
---
