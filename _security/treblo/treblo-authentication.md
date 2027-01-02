---
anonymous_access: false
api_key_in: []
api_specs:
- filename: treblo-credits-api-openapi.yml
  format: yaml
  label: Treblo Credits API
  slug: treblo-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblo/openapi/treblo-credits-api-openapi.yml
- filename: treblo-generations-api-openapi.yml
  format: yaml
  label: Treblo Generations API
  slug: treblo-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblo/openapi/treblo-generations-api-openapi.yml
- filename: treblo-health-qgalhsxmqd-api-openapi.yml
  format: yaml
  label: Treblo Health QGALHsXMqd API
  slug: treblo-health-qgalhsxmqd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblo/openapi/treblo-health-qgalhsxmqd-api-openapi.yml
- filename: treblo-uploads-api-openapi.yml
  format: yaml
  label: Treblo Uploads API
  slug: treblo-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/treblo/openapi/treblo-uploads-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Treblo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Treblo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Treblo
provider_slug: treblo
scheme_count: 1
schemes:
- credential: API key created on the API Keys page of the developer account
  description: Every request needs your API key. Send your API key in the Authorization header of every request.
  errors:
    missing_or_invalid: 400 (The API key is missing or not valid, or the API could not use something in the request.)
  format: 'Authorization: Bearer your_api_key_here'
  header: Authorization
  in: header
  name: bearerAuth
  scheme: bearer
  type: http
slug: treblo-authentication
source_filename: treblo-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Treblo authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://treblo.com/developers/docs/reference\ndocs: https://treblo.com/developers/docs\nnote: The published FastAPI spec at https://api.treblo.com/openapi.json declares no securitySchemes; the scheme below is read from the reference and guides.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer your_api_key_here'\n  description: Every request needs your API key. Send your API key in the Authorization header of every request.\n  credential: API key created on the API Keys page of the developer account\n  errors:\n    missing_or_invalid: 400 (The API key is missing or not valid, or the API could not use something in the request.)\nwebhook_signing:\n  standard: Standard Webhooks\n  headers: [webhook-id, webhook-timestamp, webhook-signature]\n  secret: account signing secret (whsec_ prefix) on the API Keys page\n  algorithm:\
  \ HMAC over {webhook-id}.{webhook-timestamp}.{body}, base64, prefixed v1,\n  rotation: If you rotate the secret on the API Keys page, the old secret stops working right away.\n"
source_yaml_url: https://artifacts.apis.io/treblo/authentication/treblo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Artificial Intelligence
- Music
- Audio
- Generative AI
- Song Generation
- Webhook
---
