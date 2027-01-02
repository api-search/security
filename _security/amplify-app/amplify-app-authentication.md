---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: MeadowBee Authentication
name_suffix: Authentication
oauth_flows: []
overview: MeadowBee declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: MeadowBee
provider_slug: amplify-app
scheme_count: 2
schemes:
- applies_to: hosted public connector (six read-only tools)
  evidence: https://meadowbee-mcp-ucocwd5roq-uc.a.run.app/.well-known/oauth-authorization-server — "MeadowBee public spelling tools work with zero login or OAuth."
  name: none
  type: none
- applies_to: Family Sync tools, local/self-hosted only
  bearer_format: Firebase ID token
  env_vars:
  - FIREBASE_PROJECT_ID
  - MEADOWBEE_PARENT_UID
  - MEADOWBEE_FIREBASE_ID_TOKEN
  evidence: 'MCP registry server.json environmentVariables for package meadowbee-mcp (MEADOWBEE_FIREBASE_ID_TOKEN isSecret: true)'
  name: firebase-id-token
  scheme: bearer
  type: http
slug: amplify-app-authentication
source_filename: amplify-app-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://raw.githubusercontent.com/viklahan/meadowbee-mcp/HEAD/README.md\ndocs: https://github.com/viklahan/meadowbee-mcp#readme\nsummary: Public hosted MCP tools need no authentication; optional Family Sync (local stdio or self-hosted only) authenticates to the family own Firebase project with a Firebase ID token supplied as an environment variable.\nschemes:\n- name: none\n  type: none\n  applies_to: hosted public connector (six read-only tools)\n  evidence: https://meadowbee-mcp-ucocwd5roq-uc.a.run.app/.well-known/oauth-authorization-server — \"MeadowBee public spelling tools work with zero login or OAuth.\"\n- name: firebase-id-token\n  type: http\n  scheme: bearer\n  bearer_format: Firebase ID token\n  applies_to: Family Sync tools, local/self-hosted only\n  env_vars:\n  - FIREBASE_PROJECT_ID\n  - MEADOWBEE_PARENT_UID\n  - MEADOWBEE_FIREBASE_ID_TOKEN\n  evidence: 'MCP registry server.json environmentVariables for package\
  \ meadowbee-mcp (MEADOWBEE_FIREBASE_ID_TOKEN isSecret: true)'\noauth_metadata:\n  protected_resource: https://meadowbee-mcp-ucocwd5roq-uc.a.run.app/.well-known/oauth-protected-resource\n  authorization_server: https://meadowbee-mcp-ucocwd5roq-uc.a.run.app/.well-known/oauth-authorization-server\n  authorization_servers: []\n  note: Both documents answer 200, but no authorization server is named; OAuth is not required.\n"
source_yaml_url: https://artifacts.apis.io/amplify-app/authentication/amplify-app-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Education
- Spelling
- Kids
- MCP
- Family
- Learning Games
---
