---
anonymous_access: false
api_key_in: []
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: derived
name: ClientProof Authentication
name_suffix: Authentication
oauth_flows: []
overview: ClientProof secures its APIs with http across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: ClientProof
provider_slug: useclientproof-com
scheme_count: 1
schemes:
- description: Agent API key from Dashboard → MCP (prefix cp_mcp_).
  name: bearerAuth
  scheme: bearer
  sources:
  - openapi/useclientproof-com-openapi.json
  type: http
slug: useclientproof-com-authentication
source_filename: useclientproof-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: derived\nsource: openapi/useclientproof-com-openapi.json\nsummary:\n  types:\n  - http\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  description: Agent API key from Dashboard → MCP (prefix cp_mcp_).\n  sources:\n  - openapi/useclientproof-com-openapi.json\n"
source_yaml_url: https://artifacts.apis.io/useclientproof-com/authentication/useclientproof-com-authentication.yml
summary_line: http · 1 scheme
tags:
- Software-as-a-Service
- Testimonials
- Marketing
- Agency Tools
- Client Management
- Web Widgets
---
