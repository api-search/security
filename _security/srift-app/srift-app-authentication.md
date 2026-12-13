---
anonymous_access: false
api_key_in: []
api_specs:
- filename: srift-app-agent-api-openapi.yml
  format: yaml
  label: SRIFT Agent API
  slug: srift-app-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-agent-api-openapi.yml
- filename: srift-app-chat-api-openapi.yml
  format: yaml
  label: SRIFT Chat API
  slug: srift-app-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-chat-api-openapi.yml
- filename: srift-app-discovery-api-openapi.yml
  format: yaml
  label: SRIFT Discovery API
  slug: srift-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-discovery-api-openapi.yml
- filename: srift-app-mcp-api-openapi.yml
  format: yaml
  label: SRIFT MCP API
  slug: srift-app-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-mcp-api-openapi.yml
- filename: srift-app-monitor-api-openapi.yml
  format: yaml
  label: SRIFT Monitor API
  slug: srift-app-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-monitor-api-openapi.yml
- filename: srift-app-peerknock-api-openapi.yml
  format: yaml
  label: SRIFT Peerknock API
  slug: srift-app-peerknock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-peerknock-api-openapi.yml
- filename: srift-app-session-api-openapi.yml
  format: yaml
  label: SRIFT Session API
  slug: srift-app-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-session-api-openapi.yml
- filename: srift-app-transfer-api-openapi.yml
  format: yaml
  label: SRIFT Transfer API
  slug: srift-app-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-transfer-api-openapi.yml
- filename: srift-app-transport-api-openapi.yml
  format: yaml
  label: SRIFT Transport API
  slug: srift-app-transport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/srift-app/openapi/srift-app-transport-api-openapi.yml
auth_types: []
description: SRIFT supports only anonymous authentication; no credentials are required.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SRIFT Authentication
name_suffix: Authentication
oauth_flows: []
overview: SRIFT declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SRIFT
provider_slug: srift-app
scheme_count: 1
schemes:
- evidence: SRIFT supports **anonymous** only.
  how_to_obtain: No credentials are needed; treat your local process as an anonymous agent with scope `srift.public` and call APIs without an Authorization header.
  name: anonymous
  type: other
slug: srift-app-authentication
source_filename: srift-app-authentication.yml
source_heading: Authentication Profile
source_url: https://srift.app/auth.md
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://srift.app/auth.md\nsources:\n- https://srift.app/auth.md\n- https://srift.app/resources/ai-agents/mcp-client-setup\ndescription: SRIFT supports only anonymous authentication; no credentials are required.\nschemes:\n- type: other\n  name: anonymous\n  evidence: SRIFT supports **anonymous** only.\n  how_to_obtain: No credentials are needed; treat your local process as an anonymous agent with scope `srift.public` and call APIs without an\n    Authorization header.\ndocs: https://srift.app/auth.md\n"
source_yaml_url: https://artifacts.apis.io/srift-app/authentication/srift-app-authentication.yml
summary_line: 1 scheme
tags:
- File Transfer
- Peer-to-Peer
- End-to-End Encryption
- Decentralized
- Open Source
- MCP Server
---
