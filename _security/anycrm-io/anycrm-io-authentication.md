---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: anyCRM Authentication
name_suffix: Authentication
oauth_flows: []
overview: anyCRM declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: anyCRM
provider_slug: anycrm-io
scheme_count: 1
schemes:
- applies_to: https://mcp.anycrm.io
  description: 'Sign-in is OAuth: the first time, the browser opens anyCRM, you sign in and press Allow. Connected assistants are listed, and can be disconnected, in anyCRM > Profile > AI assistants.'
  flow: authorization_code (browser sign-in and consent)
  metadata: 'OAuth discovery documents on mcp.anycrm.io could not be read on 2026-12-24: every /.well-known/ path returned an HTML reCAPTCHA challenge page.'
  name: anyCRM OAuth (MCP)
  permissions: 'The assistant works with the signed-in user''s rights: a staff member reaches only the sections the owner gave them.'
  type: oauth2
slug: anycrm-io-authentication
source_filename: anycrm-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/kvlkstudio/anycrm-ai-plugins/blob/main/README.md\ndocs: https://github.com/kvlkstudio/anycrm-ai-plugins/blob/main/README.md\nschemes:\n- name: anyCRM OAuth (MCP)\n  type: oauth2\n  applies_to: https://mcp.anycrm.io\n  flow: authorization_code (browser sign-in and consent)\n  description: 'Sign-in is OAuth: the first time, the browser opens anyCRM, you sign in and press Allow. Connected assistants\n    are listed, and can be disconnected, in anyCRM > Profile > AI assistants.'\n  permissions: 'The assistant works with the signed-in user''s rights: a staff member reaches only the sections the owner\n    gave them.'\n  metadata: 'OAuth discovery documents on mcp.anycrm.io could not be read on 2026-12-24: every /.well-known/ path returned\n    an HTML reCAPTCHA challenge page.'\napi_keys:\n  note: No public REST API key is documented. The MCP tool get_plugin_key exists for sales-channel plugins (README tool list);\n\
  \    its use is not documented publicly.\n"
source_yaml_url: https://artifacts.apis.io/anycrm-io/authentication/anycrm-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- CRM
- Small Business
- Appointments
- Point-of-Sale
- E-Commerce
- MCP
- Ukraine
---
