---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Vates Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vates declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Vates
provider_slug: vates
scheme_count: 2
schemes:
- description: Authentication token passed as the authenticationToken cookie; created with xo-cli create-token or the REST API, expires and can be revoked.
  in: cookie
  name: authenticationToken
  type: apiKey
- description: Username and password as a Basic Authorization header.
  scheme: basic
  type: http
slug: vates-authentication
source_filename: vates-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Xen Orchestra REST API authentication\ngenerated: '2026-11-24'\nmethod: searched\nsource: https://docs.xen-orchestra.com/automation/restapi\ndocs: https://docs.xen-orchestra.com/automation/restapi\nschemes:\n- type: apiKey\n  in: cookie\n  name: authenticationToken\n  description: Authentication token passed as the authenticationToken cookie; created with xo-cli create-token or the REST\n    API, expires and can be revoked.\n- type: http\n  scheme: basic\n  description: Username and password as a Basic Authorization header.\nnote: Exactly one form per request; sending both returns 400. Invalid credentials return 401. Non-admin users are limited\n  by RBAC.\n"
source_yaml_url: https://artifacts.apis.io/vates/authentication/vates-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Virtualization
- Hypervisor
- Infrastructure
- Backup
- Open Source
- DevOps
- MCP
---
