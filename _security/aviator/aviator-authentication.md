---
anonymous_access: false
api_key_in: []
api_specs:
- filename: aviator-openapi-generated.yml
  format: yaml
  label: Aviator API
  slug: aviator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aviator/openapi/_ae-authored/aviator-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Aviator Authentication
name_suffix: Authentication
oauth_flows: []
overview: Aviator declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Aviator
provider_slug: aviator
scheme_count: 2
schemes:
- applies_to:
  - REST API api.aviator.co/api/v1
  - Runbooks API
  - Releases API
  - GraphQL API
  header: 'Authorization: Bearer <aviator_token>'
  issuance: Created in the web app at https://app.aviator.co/settings/personal/api_token with a name and an expiration (the tutorial uses 30 days); value shown once.
  name: bearer
  scheme: bearer
  token_format: av_uat_ prefix (User Access Token), e.g. "av_uat_abcdefghijklmnopqrstuvwxyz" as shown in the docs
  type: http
- name: cli-oauth
  note: The aviator CLI documents "aviator login" as OAuth (Preferred); the flow and endpoints are not documented for direct API use.
  type: oauth2
slug: aviator-authentication
source_filename: aviator-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource:\n- https://docs.aviator.co/api/graphql-api-quickstart\n- https://docs.aviator.co/api/reference/json-api\n- https://docs.aviator.co/verify/reference/cli\n- https://docs.aviator.co/api/reference/webhooks\ndocs: https://docs.aviator.co/api/graphql-api-quickstart\ndocs_pages:\n- https://docs.aviator.co/api/graphql-api-quickstart\n- https://docs.aviator.co/api/reference/json-api\n- https://docs.aviator.co/verify/reference/cli\n- https://docs.aviator.co/api/reference/webhooks\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <aviator_token>'\n  applies_to: [REST API api.aviator.co/api/v1, Runbooks API, Releases API, GraphQL API]\n  token_format: av_uat_ prefix (User Access Token), e.g. \"av_uat_abcdefghijklmnopqrstuvwxyz\" as shown in the docs\n  issuance: Created in the web app at https://app.aviator.co/settings/personal/api_token with a name and an expiration (the tutorial uses 30 days);\
  \ value shown once.\n- name: cli-oauth\n  type: oauth2\n  note: The aviator CLI documents \"aviator login\" as OAuth (Preferred); the flow and endpoints are not documented for direct API use.\nwebhook_verification:\n  header: X-Aviator-Signature-SHA256\n  algorithm: HMAC-SHA256 of the exact HTTP body using the webhook signing secret from Integrations > Webhooks\n"
source_yaml_url: https://artifacts.apis.io/aviator/authentication/aviator-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Developer Tools
- Merge Queue
- Code Review
- Continuous Integration
- Release Management
- Stacked Pull Requests
- GraphQL
- Webhook
- Artificial Intelligence
---
