---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nuanced-file-api-openapi.yml
  format: yaml
  label: Nuanced File API
  slug: nuanced-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuanced/openapi/nuanced-file-api-openapi.yml
- filename: nuanced-symbol-api-openapi.yml
  format: yaml
  label: Nuanced Symbol API
  slug: nuanced-symbol-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuanced/openapi/nuanced-symbol-api-openapi.yml
- filename: nuanced-system-api-openapi.yml
  format: yaml
  label: Nuanced System API
  slug: nuanced-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nuanced/openapi/nuanced-system-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Nuanced Authentication
name_suffix: Authentication
oauth_flows: []
overview: Nuanced secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: Nuanced
provider_slug: nuanced
scheme_count: 1
schemes:
- bearerFormat: JWT
  documented: false
  name: bearer_auth
  scheme: bearer
  sources:
  - openapi/nuanced-lsp-openapi.yml
  type: http
slug: nuanced-authentication
source_filename: nuanced-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://github.com/nuanced-dev/lsp/blob/main/docs/overview.md\ndocs: https://github.com/nuanced-dev/lsp/blob/main/docs/overview.md\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer_auth\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/nuanced-lsp-openapi.yml\n  documented: false\nnote: 'The OpenAPI contract declares a global bearer_auth (http bearer, JWT) requirement, but the reference docs state: \"Nuanced LSP does not currently support authorization. If your use case requires authorization, please contact us.\" The service is self-hosted (default http://localhost:4444/v1) and the CLI takes no credentials. The Nuanced desktop app''s local MCP server is authenticated by a private key embedded in its URL (http://127.0.0.1:<port>/mcp/<key>), resettable via Settings > MCP > Reset key (https://docs.nuanced.dev/coding-agents).'\n"
source_yaml_url: https://artifacts.apis.io/nuanced/authentication/nuanced-authentication.yml
summary_line: http · 1 scheme
tags:
- Company
- Developer Tools
- Documentation
- AI Agents
- Model Context Protocol
- Collaboration
- Desktop Application
---
