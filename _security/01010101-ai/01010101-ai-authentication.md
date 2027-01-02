---
anonymous_access: true
api_key_in: []
api_specs:
- filename: 01010101-ai-openapi-generated.yml
  format: yaml
  label: 01010101.ai Check REST API
  slug: check-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/01010101-ai/openapi/_ae-authored/01010101-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: 01010101.ai Authentication
name_suffix: Authentication
oauth_flows: []
overview: 01010101.ai declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: 01010101.ai
provider_slug: 01010101-ai
scheme_count: 4
schemes:
- applies_to:
  - check tools (MCP and REST)
  - SwitchCheck tools
  name: anonymous
  note: Anonymous check calls need no credential and carry no trusted identity.
  type: none
- applies_to:
  - memory_store
  - memory_recall
  - memory_forget
  - memory_rotate
  - memory_revoke
  in: tool arguments (namespace_id + token)
  name: memory namespace token
  note: memory_open returns namespace_id+token (shown once, no recovery if lost); memory_rotate replaces the token.
  type: apiKey
- applies_to:
  - PATCH /api/submissions/<id>
  - GET /api/submissions/<id>
  header: X-Receipt-Token
  in: header
  name: X-Receipt-Token
  note: the token from the submission receipt (only the hash is stored)
  type: apiKey
- applies_to:
  - pydpop gateway
  name: DPoP
  note: the pydpop gateway answers 401 with a DPoP challenge
  scheme: DPoP
  type: http
slug: 01010101-ai-authentication
source_filename: 01010101-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://01010101.ai/agent-onboarding.md\n- https://01010101.ai/.well-known/oauth-protected-resource\ndocs: https://01010101.ai/agent-onboarding.md\nschemes:\n- name: anonymous\n  type: none\n  applies_to:\n  - check tools (MCP and REST)\n  - SwitchCheck tools\n  note: Anonymous check calls need no credential and carry no trusted identity.\n- name: memory namespace token\n  type: apiKey\n  in: tool arguments (namespace_id + token)\n  applies_to:\n  - memory_store\n  - memory_recall\n  - memory_forget\n  - memory_rotate\n  - memory_revoke\n  note: memory_open returns namespace_id+token (shown once, no recovery if lost); memory_rotate replaces the token.\n- name: X-Receipt-Token\n  type: apiKey\n  in: header\n  header: X-Receipt-Token\n  applies_to:\n  - PATCH /api/submissions/<id>\n  - GET /api/submissions/<id>\n  note: the token from the submission receipt (only the hash is stored)\n- name: DPoP\n  type: http\n  scheme: DPoP\n\
  \  applies_to:\n  - pydpop gateway\n  note: the pydpop gateway answers 401 with a DPoP challenge\noauth:\n  authorization_servers: []\n  note: No OAuth authorization server operates here (RFC 9728 protected-resource document lists none).\n"
source_yaml_url: https://artifacts.apis.io/01010101-ai/authentication/01010101-ai-authentication.yml
summary_line: 4 schemes
tags:
- Company
- MCP
- Security
- Agents
- Artificial Intelligence
- Compliance
- Supply Chain Security
- Email Authentication
---
