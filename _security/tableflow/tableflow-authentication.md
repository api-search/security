---
anonymous_access: false
api_key_in: []
api_specs:
- filename: tableflow-openapi-generated.yml
  format: yaml
  label: TableFlow API
  slug: tableflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tableflow/openapi/_ae-authored/tableflow-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TableFlow Authentication
name_suffix: Authentication
oauth_flows: []
overview: TableFlow declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TableFlow
provider_slug: tableflow
scheme_count: 1
schemes:
- description: Workspace API key sent as a Bearer token on every request to https://api.tableflow.com/v2.
  failure: '401 {"error": "Invalid or missing API key"}'
  format: 'Authorization: Bearer YOUR_API_KEY'
  header: Authorization
  name: bearer
  scheme: bearer
  type: http
slug: tableflow-authentication
source_filename: tableflow-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: TableFlow authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://docs.tableflow.com/api-reference/upload-file.md\ndocs: https://docs.tableflow.com/api-reference/extractions/overview.md\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  header: Authorization\n  format: 'Authorization: Bearer YOUR_API_KEY'\n  description: Workspace API key sent as a Bearer token on every request to https://api.tableflow.com/v2.\n  failure: '401 {\"error\": \"Invalid or missing API key\"}'\noauth: false\nnote: No OAuth, scopes or key prefixes are documented.\n"
source_yaml_url: https://artifacts.apis.io/tableflow/authentication/tableflow-authentication.yml
summary_line: 1 scheme
tags:
- Document Extraction
- Automation
- Wholesale
- Manufacturing
- Financial Services
- Document Processing
- Data Extraction
- Webhook
---
