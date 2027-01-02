---
anonymous_access: false
api_key_in: []
api_specs:
- filename: 3dsecure-io-openapi-generated.yml
  format: yaml
  label: 3dsecure.io 3-D Secure Server (3DSS) API
  slug: 3d-secure-server-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/3dsecure-io/openapi/_ae-authored/3dsecure-io-openapi-generated.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: 3dsecure.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: 3dsecure.io secures its APIs with apiKey and http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: 3dsecure.io
provider_slug: 3dsecure-io
scheme_count: 2
schemes:
- applies_to: 3-D Secure Server (3DSS) API - service.3dsecure.io and service.sandbox.3dsecure.io
  failure: HTTP 401 with plain-text body "Invalid API Key"
  format: UUID
  header: APIKey
  in: header
  name: APIKey
  type: apiKey
- applies_to: MPI API (3-D Secure 1, retired) - mpi.3dsecure.io
  description: Provide your API key as the username and a blank string as password.
  name: basicAuth
  scheme: basic
  source: https://docs.3dsecure.io/3dsv1/
  type: http
slug: 3dsecure-io-authentication
source_filename: 3dsecure-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: 3dsecure.io authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://docs.3dsecure.io/3dsv2/server-information.html\ndocs: https://docs.3dsecure.io/3dsv2/server-information.html\nschemes:\n- name: APIKey\n  type: apiKey\n  in: header\n  header: APIKey\n  format: UUID\n  applies_to: 3-D Secure Server (3DSS) API - service.3dsecure.io and service.sandbox.3dsecure.io\n  failure: HTTP 401 with plain-text body \"Invalid API Key\"\n- name: basicAuth\n  type: http\n  scheme: basic\n  applies_to: MPI API (3-D Secure 1, retired) - mpi.3dsecure.io\n  description: Provide your API key as the username and a blank string as password.\n  source: https://docs.3dsecure.io/3dsv1/\ncredential_issuance: API keys are obtained by signing up at https://www.3dsecure.io/signup/ and managed in the dashboard (https://dashboard.3dsecure.io/).\n"
source_yaml_url: https://artifacts.apis.io/3dsecure-io/authentication/3dsecure-io-authentication.yml
summary_line: apiKey/http · header APIKey · 2 schemes
tags:
- Company
- Payments
- 3-D Secure
- Authentication
- Fraud Prevention
- Cards
- EMVCo
---
