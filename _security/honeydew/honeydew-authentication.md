---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Honeydew Authentication
name_suffix: Authentication
oauth_flows: []
overview: Honeydew declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Honeydew
provider_slug: honeydew
scheme_count: 3
schemes:
- applies_to:
  - honeydew:honeydew-graphql-api
  - honeydew:honeydew-sql-interface
  - honeydew:honeydew-mcp-server
  description: An API key and secret; the `api_key` value (e.g. `hdapi_a1b2c3d4e5f6g7h8`) is used as the username and the secret as the password. "You cannot use the GraphQL API with a Honeydew username and password." The secret is returned only once, at creation.
  key_prefix: hdapi_
  key_types:
  - organization-level (service account, own role Admin/Editor/Viewer, optional workspace restriction)
  - per-user (assumes the user's role; disabled by default, admin-only or self-service modes)
  name: api-key-and-secret
  scheme: basic
  type: http
- applies_to:
  - honeydew:honeydew-mcp-server
  description: 'OAuth is the recommended MCP authentication; the client prompts the user to accept the OAuth authorization. HTTP Basic (`Authorization: Basic <base64 key:secret>`) is the alternative.'
  name: oauth
  type: oauth2
- applies_to:
  - honeydew:honeydew-xmla-endpoint
  description: Windows Authentication (Kerberos) for the XMLA endpoint, for users on domain-joined Windows machines connecting from Excel.
  name: windows-authentication
  status: beta
  type: kerberos
slug: honeydew-authentication
source_filename: honeydew-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://honeydew.ai/docs/access-control/api-keys\ndocs: https://honeydew.ai/docs/access-control/api-keys\nschemes:\n- name: api-key-and-secret\n  type: http\n  scheme: basic\n  applies_to:\n  - honeydew:honeydew-graphql-api\n  - honeydew:honeydew-sql-interface\n  - honeydew:honeydew-mcp-server\n  description: An API key and secret; the `api_key` value (e.g. `hdapi_a1b2c3d4e5f6g7h8`) is used as the username and the secret as the password. \"You cannot use the GraphQL API with a Honeydew username\n    and password.\" The secret is returned only once, at creation.\n  key_prefix: hdapi_\n  key_types:\n  - organization-level (service account, own role Admin/Editor/Viewer, optional workspace restriction)\n  - per-user (assumes the user's role; disabled by default, admin-only or self-service modes)\n- name: oauth\n  type: oauth2\n  applies_to:\n  - honeydew:honeydew-mcp-server\n  description: 'OAuth is the recommended MCP authentication;\
  \ the client prompts the user to accept the OAuth authorization. HTTP Basic (`Authorization: Basic <base64 key:secret>`) is the alternative.'\n- name: windows-authentication\n  type: kerberos\n  applies_to:\n  - honeydew:honeydew-xmla-endpoint\n  status: beta\n  description: Windows Authentication (Kerberos) for the XMLA endpoint, for users on domain-joined Windows machines connecting from Excel.\nauthorization:\n  model: role-based (Admin, Editor, Viewer); each GraphQL query/mutation documents its required permission.\n  ip_access_control: Recommended; set up via support@honeydew.ai.\nrelated_docs:\n- https://honeydew.ai/docs/integration/graphql-api\n- https://honeydew.ai/docs/integration/mcp\n- https://honeydew.ai/docs/access-control/windows-authentication\n"
source_yaml_url: https://artifacts.apis.io/honeydew/authentication/honeydew-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Semantic Layer
- Business Intelligence
- Artificial Intelligence
- Data Warehouse
- Analytics
- GraphQL
- MCP
- Snowflake
- Metrics
---
