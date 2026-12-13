---
anonymous_access: false
api_key_in: []
api_specs:
- filename: qrvote-org-admin-api-openapi.yml
  format: yaml
  label: QRvote Admin API
  slug: qrvote-org-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-admin-api-openapi.yml
- filename: qrvote-org-c-api-openapi.yml
  format: yaml
  label: QRvote C API
  slug: qrvote-org-c-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-c-api-openapi.yml
- filename: qrvote-org-health-api-openapi.yml
  format: yaml
  label: QRvote Health API
  slug: qrvote-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qrvote-org/openapi/qrvote-org-health-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: derived
name: QRvote Authentication
name_suffix: Authentication
oauth_flows:
- authorizationCode
overview: QRvote secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions. OAuth 2.0 is offered via the authorizationCode flow(s).
provider_name: QRvote
provider_slug: qrvote-org
scheme_count: 2
schemes:
- description: The organizer key from the organizer link (#key=…). Grants full control of that one contest, survey or hunt.
  name: organizerKey
  scheme: bearer
  sources:
  - openapi/qrvote-org-openapi.json
  type: http
- description: Sign in as the organizer (OAuth 2.1 with PKCE; clients register themselves at https://qrvote.org/oauth/register or use a Client ID Metadata Document). The organizer picks which contests and Read or Manage at https://qrvote.org/connect. Tokens work on the operations documented here, for those contests only. See https://qrvote.org/auth.md
  flows:
  - authorizationUrl: https://qrvote.org/authorize
    flow: authorizationCode
    scopes: 2
    tokenUrl: https://qrvote.org/oauth/token
  name: signIn
  sources:
  - openapi/qrvote-org-openapi.json
  type: oauth2
slug: qrvote-org-authentication
source_filename: qrvote-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: derived\nsource: openapi/qrvote-org-openapi.json\nsummary:\n  types:\n  - http\n  - oauth2\n  oauth2_flows:\n  - authorizationCode\nschemes:\n- name: organizerKey\n  type: http\n  scheme: bearer\n  description: The organizer key from the organizer link (#key=…). Grants full control of that\n    one contest, survey or hunt.\n  sources:\n  - openapi/qrvote-org-openapi.json\n- name: signIn\n  type: oauth2\n  flows:\n  - flow: authorizationCode\n    authorizationUrl: https://qrvote.org/authorize\n    tokenUrl: https://qrvote.org/oauth/token\n    scopes: 2\n  description: Sign in as the organizer (OAuth 2.1 with PKCE; clients register themselves at\n    https://qrvote.org/oauth/register or use a Client ID Metadata Document). The organizer picks\n    which contests and Read or Manage at https://qrvote.org/connect. Tokens work on the operations\n    documented here, for those contests only. See https://qrvote.org/auth.md\n  sources:\n  - openapi/qrvote-org-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/qrvote-org/authentication/qrvote-org-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- QR Codes
- Voting
- Surveys
- Quizzes
- Scavenger Hunts
- Free
---
