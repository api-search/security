---
anonymous_access: false
api_key_in:
- cookie
api_specs:
- filename: halmos-labs-catalogue-api-openapi.yml
  format: yaml
  label: Halmos Labs Catalogue API
  slug: halmos-labs-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-catalogue-api-openapi.yml
- filename: halmos-labs-companies-api-openapi.yml
  format: yaml
  label: Halmos Labs Companies API
  slug: halmos-labs-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-companies-api-openapi.yml
- filename: halmos-labs-facilities-api-openapi.yml
  format: yaml
  label: Halmos Labs Facilities API
  slug: halmos-labs-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-facilities-api-openapi.yml
- filename: halmos-labs-requests-api-openapi.yml
  format: yaml
  label: Halmos Labs Requests API
  slug: halmos-labs-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-requests-api-openapi.yml
- filename: halmos-labs-vocabulary-api-openapi.yml
  format: yaml
  label: Halmos Labs Vocabulary API
  slug: halmos-labs-vocabulary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/halmos-labs/openapi/halmos-labs-vocabulary-api-openapi.yml
auth_types:
- apiKey
- http
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: Halmos Labs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Halmos Labs secures its APIs with apiKey and http across 3 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Halmos Labs
provider_slug: halmos-labs
scheme_count: 3
schemes:
- description: 'API key created at /account?view=api-keys. Send Authorization: Bearer <api-key>. Read-only keys allow reads and request preparation; read/write keys also allow saving, uploading and submitting.'
  name: requestAccount
  scheme: bearer
  sources:
  - openapi/halmos-labs-openapi.yml
  type: http
- description: Signed-in website session. Cookie-authenticated writes require the website's CSRF protections. An explicit Authorization header takes precedence and invalid keys never fall back to the cookie.
  in: cookie
  name: accountSession
  parameter: beacon_session
  sources:
  - openapi/halmos-labs-openapi.yml
  type: apiKey
- description: MCP account tools use OAuth account authorization through the MCP client (documented on docs/mcp; no OAuth flow is declared in the OpenAPI).
  name: mcp-oauth
  sources:
  - https://physicalvalidation.com/docs/mcp
  type: oauth2
slug: halmos-labs-authentication
source_filename: halmos-labs-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: searched\nsource: https://physicalvalidation.com/docs/api\nsummary:\n  types:\n  - apiKey\n  - http\n  api_key_in:\n  - cookie\nschemes:\n- name: requestAccount\n  type: http\n  scheme: bearer\n  description: 'API key created at /account?view=api-keys. Send Authorization: Bearer <api-key>. Read-only\n    keys allow reads and request preparation; read/write keys also allow saving, uploading and submitting.'\n  sources:\n  - openapi/halmos-labs-openapi.yml\n- name: accountSession\n  type: apiKey\n  in: cookie\n  parameter: beacon_session\n  description: Signed-in website session. Cookie-authenticated writes require the website's CSRF protections.\n    An explicit Authorization header takes precedence and invalid keys never fall back to the cookie.\n  sources:\n  - openapi/halmos-labs-openapi.yml\n- name: mcp-oauth\n  type: oauth2\n  description: MCP account tools use OAuth account authorization through the MCP client (documented on\n    docs/mcp;\
  \ no OAuth flow is declared in the OpenAPI).\n  sources:\n  - https://physicalvalidation.com/docs/mcp\ndocs: https://physicalvalidation.com/docs/api\nnotes:\n- 'Docs: \"For REST account and catalogue operations, use Authorization: Bearer <api-key> from /account?view=api-keys\n  or a website session. Cookie writes require browser verification. Discovery and format schemas are public.\n  Email codes and earlier tokens are retired.\"'\n- 'MCP (https://physicalvalidation.com/mcp): \"Connect through OAuth or send an account API key in the\n  Authorization bearer header. Keep credentials out of tool arguments.\" MCP catalogue reads remain public\n  (OpenAPI info.description).'\n- 'Key permission levels: read-only keys allow reads and request preparation; read/write keys also allow\n  saving, deleting, uploading and submitting (docs/cli).'\nsee_also:\n- https://physicalvalidation.com/docs/cli\n- https://physicalvalidation.com/docs/mcp\n"
source_yaml_url: https://artifacts.apis.io/halmos-labs/authentication/halmos-labs-authentication.yml
summary_line: apiKey/http · 3 schemes
tags:
- Company
- Drug Development
- Life Sciences
- Laboratory Automation
- AI Agents
- Biotechnology
- Scientific Research
- MCP
---
