---
anonymous_access: false
api_key_in: []
api_specs:
- filename: humanly-openapi-generated.yml
  format: yaml
  label: Humanly Gather API
  slug: gather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/humanly/openapi/_ae-authored/humanly-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Humanly Authentication
name_suffix: Authentication
oauth_flows: []
overview: Humanly declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Humanly
provider_slug: humanly
scheme_count: 2
schemes:
- description: The Gather API uses API Key authentication via a simple header. All requests must include your API key in the `x-api-key` header.
  id: apiKey
  in: header
  key_format: API keys are prefixed with `qapi_` followed by a secure random string
  key_prefix: qapi_
  name: x-api-key
  preferred: true
  scope: API keys are scoped to your organization/team level
  type: apiKey
- declared_in_spec: false
  description: 'Humanly still accepts an older transport format for the same Gather API key: Authorization: Basic base64(organizationId:apiKey). Use x-api-key for all new integrations.'
  id: legacyBasic
  legacy: true
  scheme: basic
  type: http
slug: humanly-authentication
source_filename: humanly-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Humanly authentication\ngenerated: '2026-12-16'\nmethod: searched\nsource: https://docs.humanly.io/getting-started/authentication\ndocs: https://docs.humanly.io/getting-started/authentication\nschemes:\n- id: apiKey\n  type: apiKey\n  in: header\n  name: x-api-key\n  description: \"The Gather API uses API Key authentication via a simple header. All requests must include your API key in the `x-api-key` header.\"\n  key_prefix: qapi_\n  key_format: \"API keys are prefixed with `qapi_` followed by a secure random string\"\n  scope: \"API keys are scoped to your organization/team level\"\n  preferred: true\n- id: legacyBasic\n  type: http\n  scheme: basic\n  description: \"Humanly still accepts an older transport format for the same Gather API key: Authorization: Basic base64(organizationId:apiKey). Use x-api-key for all new integrations.\"\n  legacy: true\n  declared_in_spec: false\nkey_management:\n  issuance: \"Humanly issues and revokes Gather API keys for you. Contact\
  \ your Humanly partner success contact. There is no API to create, list or revoke keys.\"\n  self_service: false\n  multiple_keys: true\n  rotation: \"API keys can be rotated/revoked without affecting other keys\"\n  team_scoped_keys: true\npermission_scopes:\n  docs: https://docs.humanly.io/getting-started/permission-scopes\n  note: These are API-key permission scopes, not OAuth scopes; the API documents no OAuth flow.\n  scopes:\n  - name: gather\n    routes: /qsi/gather/*\n    description: Customers using the Gather interview API\n  - name: sensitive_pii\n    routes: The includeSensitive fields on candidate profiles\n    description: Granted per org on a dedicated organization key\n  wrong_scope_status: 403\nerrors:\n  missing_key: {status: 401, code: UNAUTHORIZED, message: Missing authentication header}\n  invalid_key: {status: 401, code: UNAUTHORIZED, message: Invalid API key}\n  insufficient_scope: {status: 403, note: \"If error.details.required is present, the key lacks that scope\"\
  }\nenvironments:\n- name: production (US)\n  base_url: https://aic-partners.humanly.io\n- name: staging\n  base_url: https://aic-partners.staging.humanly.dev\n  source: https://docs.humanly.io/guides/best-practices\n"
source_yaml_url: https://artifacts.apis.io/humanly/authentication/humanly-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Recruiting
- Hiring
- Human Resources
- Artificial Intelligence
- Interviews
- Candidate Screening
---
