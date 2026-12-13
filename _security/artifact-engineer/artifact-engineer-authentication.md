---
anonymous_access: false
api_key_in: []
api_specs:
- filename: artifact-engineer-openapi-generated.yml
  format: yaml
  label: Artifact API
  slug: artifact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artifact-engineer/openapi/_ae-authored/artifact-engineer-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Artifact Authentication
name_suffix: Authentication
oauth_flows: []
overview: Artifact declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Artifact
provider_slug: artifact-engineer
scheme_count: 1
schemes:
- credential: API key
  description: Pass the API key as a Bearer token on every request. Keys are created in the app under profile menu -> API Keys & Documentation, are shown once, and inherit the creating user's permission level.
  header: 'Authorization: Bearer <YOUR_API_KEY>'
  name: bearer
  scheme: bearer
  type: http
slug: artifact-engineer-authentication
source_filename: artifact-engineer-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://www.artifact.engineer/tutorials/using-the-artifact-api\ndocs: https://app.artifact.engineer/api/v1/docs\nname: Artifact API authentication\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <YOUR_API_KEY>'\n  credential: API key\n  description: Pass the API key as a Bearer token on every request. Keys are created in the app under profile menu -> API Keys & Documentation, are shown once, and inherit the creating user's permission level.\nkey_management:\n  creation: In-app only (API Keys & Documentation modal). Administrators can always create keys; Editors only when an Administrator checks \"Allow Editors to Create API Keys\" in Admin Controls.\n  key_name_min_length: 10\n  expiry: Expires In 7-365 days, set at creation.\n  permissions: Keys inherit your permission level. If your permission level changes, your keys' permissions change with it. Write endpoints need a key whose\
  \ creator is an Editor or Administrator.\n  scope: Every request is scoped to your organization.\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/artifact-engineer/authentication/artifact-engineer-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Electrical Design
- ECAD
- Hardware Engineering
- Wire Harness
- CAD
- Engineering Software
---
