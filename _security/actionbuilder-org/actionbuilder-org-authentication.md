---
anonymous_access: false
api_key_in: []
api_specs:
- filename: actionbuilder-org-openapi-generated.yml
  format: yaml
  label: Action Builder API
  slug: actionbuilder-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actionbuilder-org/openapi/_ae-authored/actionbuilder-org-openapi-generated.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Action Builder Authentication
name_suffix: Authentication
oauth_flows: []
overview: Action Builder secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Action Builder
provider_slug: actionbuilder-org
scheme_count: 1
schemes:
- description: Each organization has one API key that grants access to all of that organization's campaigns. Admins generate, copy or revoke it on the API and Integrations page of the Admin Menu. "API keys must be sent as a header in this format - OSDI-API-Token your_api_key_here".
  header: OSDI-API-Token
  in: header
  name: OSDI-API-Token
  rotation: Admins can generate a new key or revoke the existing key in the UI.
  scope: organization
  type: apiKey
slug: actionbuilder-org-authentication
source_filename: actionbuilder-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Action Builder authentication\ngenerated: '2026-12-30'\nmethod: searched\nsource: https://www.actionbuilder.org/docs/v1/index.html#getting-started\ndocs: https://www.actionbuilder.org/docs/v1/index.html#getting-started\nschemes:\n- name: OSDI-API-Token\n  type: apiKey\n  in: header\n  header: OSDI-API-Token\n  description: Each organization has one API key that grants access to all of that organization's campaigns. Admins generate, copy or revoke it on the API and Integrations page of the Admin Menu. \"API keys must be sent as a header in this format - OSDI-API-Token your_api_key_here\".\n  scope: organization\n  rotation: Admins can generate a new key or revoke the existing key in the UI.\nnotes:\n- An API key is required to access most of the API.\n- Keep your API key secret. Anyone with your API key will be able to access any data in your account. Therefore, the API is not suitable for JavaScript implementations.\n- No OAuth, scopes or per-user tokens are documented.\n"
source_yaml_url: https://artifacts.apis.io/actionbuilder-org/authentication/actionbuilder-org-authentication.yml
summary_line: apiKey · header OSDI-API-Token · 1 scheme
tags:
- Company
- Organizing
- Labor Unions
- Advocacy
- CRM
- OSDI
- HAL
- Nonprofit
---
