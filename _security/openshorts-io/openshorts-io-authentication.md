---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: OpenShorts.io Authentication
name_suffix: Authentication
oauth_flows: []
overview: OpenShorts.io declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: OpenShorts.io
provider_slug: openshorts-io
scheme_count: 1
schemes:
- format: 'Authorization: Bearer os_…'
  header: Authorization
  in: header
  key_prefix: os_
  name: Personal API key
  obtain: Sign in, open Settings → API keys and create a key. It starts with os_ and is shown once
  revocation: deleting the key stops it at once
  scheme: bearer
  type: http
slug: openshorts-io-authentication
source_filename: openshorts-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://openshorts.io/api\ndocs: https://openshorts.io/api#key\nschemes:\n- name: Personal API key\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  format: 'Authorization: Bearer os_…'\n  key_prefix: os_\n  obtain: Sign in, open Settings → API keys and create a key. It starts with os_ and is shown once\n  revocation: deleting the key stops it at once\nsummary: The hosted MCP server takes a personal Bearer key; OAuth is not offered (the docs note ChatGPT connectors\n  expect OAuth, so ChatGPT is not supported yet).\n"
source_yaml_url: https://artifacts.apis.io/openshorts-io/authentication/openshorts-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Video
- Artificial Intelligence
- Video Clipping
- Captions
- Short-Form Video
- MCP
- Open Source
- Content Creation
---
