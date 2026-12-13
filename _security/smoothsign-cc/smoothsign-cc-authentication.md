---
anonymous_access: false
api_key_in: []
api_specs:
- filename: smoothsign-cc-documents-api-openapi.yml
  format: yaml
  label: SmoothSign Documents API
  slug: smoothsign-cc-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smoothsign-cc/openapi/smoothsign-cc-documents-api-openapi.yml
auth_types:
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: SmoothSign Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: SmoothSign secures its APIs with oauth2 across 1 declared security scheme, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: SmoothSign
provider_slug: smoothsign-cc
scheme_count: 1
schemes:
- flows:
  - authorizationUrl: https://smoothsign.cc/api/public/ai/oauth/authorize
    flow: authorizationCode
    scopes: 1
    tokenUrl: https://smoothsign.cc/api/public/ai/oauth/token
  name: oauth
  sources:
  - openapi/smoothsign-cc-openapi.yml
  type: oauth2
slug: smoothsign-cc-authentication
source_filename: smoothsign-cc-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: derived\nsource: openapi/smoothsign-cc-openapi.yml\nsummary:\n  types:\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: oauth\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://smoothsign.cc/api/public/ai/oauth/authorize\n    tokenUrl: https://smoothsign.cc/api/public/ai/oauth/token\n    scopes: 1\n  sources:\n  - openapi/smoothsign-cc-openapi.yml\n"
source_yaml_url: https://artifacts.apis.io/smoothsign-cc/authentication/smoothsign-cc-authentication.yml
summary_line: oauth2 · 1 scheme
tags:
- Digital Signing
- Email Signing
- SMS Verification
---
