---
anonymous_access: false
api_key_in: []
api_specs:
- filename: teachwithkoala-com-openapi-generated.yml
  format: yaml
  label: Koala Enterprise API
  slug: koala-enterprise-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/teachwithkoala-com/openapi/_ae-authored/teachwithkoala-com-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Koala Authentication
name_suffix: Authentication
oauth_flows: []
overview: Koala declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Koala
provider_slug: teachwithkoala-com
scheme_count: 1
schemes:
- description: Enterprise API token issued by the Koala team when your enterprise account is set up. It grants full access to your organization's data; contact Koala support to rotate it. Requests with a missing or invalid token return 401 Unauthorized.
  format: 'Authorization: Bearer YOUR_API_TOKEN'
  header: Authorization
  in: header
  issuance: manual (Koala team, enterprise accounts only)
  name: bearer
  scheme: bearer
  scopes: null
  type: http
slug: teachwithkoala-com-authentication
source_filename: teachwithkoala-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://business.teachwithkoala.com/docs/api#authentication\ndocs: https://business.teachwithkoala.com/docs/api#authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_TOKEN'\n  description: Enterprise API token issued by the Koala team when your enterprise account is set up. It grants full access to your organization's data; contact Koala support to rotate it. Requests with a missing or invalid token return 401 Unauthorized.\n  issuance: manual (Koala team, enterprise accounts only)\n  scopes: null\nwebhook_auth:\n  type: bearer\n  description: 'Every webhook request includes Authorization: Bearer YOUR_WEBHOOK_TOKEN — the secret token you give the Koala team; verify it on every delivery.'\nself_service: false\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/teachwithkoala-com/authentication/teachwithkoala-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Education
- Online Tutoring
- Virtual Classroom
- Whiteboard
- Video Recording
- White Label
- Webhook
---
