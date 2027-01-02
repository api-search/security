---
anonymous_access: true
api_key_in: []
api_specs:
- filename: zd-ai-net-book-qa-api-openapi.yml
  format: yaml
  label: zdai 零缺陷AI研究会 Book Qa API
  slug: zd-ai-net-book-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zd-ai-net/openapi/zd-ai-net-book-qa-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: zdai 零缺陷AI研究会 Authentication
name_suffix: Authentication
oauth_flows: []
overview: zdai 零缺陷AI研究会 declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: zdai 零缺陷AI研究会
provider_slug: zd-ai-net
scheme_count: 3
schemes:
- description: 'Book Q&A REST endpoint is public with no authentication (openapi.json: 授权：无需鉴权，公开可调用); anonymous A2A calls allowed within per-IP quotas.'
  name: anonymous
  type: none
- description: Required for commercial /api/v1/* calls and the paid quality-diagnose unit; missing/invalid 401, disabled 403, quota 402 (contracts). Declared in the agent card securitySchemes.
  in: header
  name: X-ZDAT-Key
  parameter: X-ZDAT-Key
  type: apiKey
- description: Raises A2A daily task quota to pro 300 / ent 2000 (Agent API page, agent card taskSupport.quotas).
  in: header
  name: X-Api-Key
  parameter: X-Api-Key
  type: apiKey
slug: zd-ai-net-authentication
source_filename: zd-ai-net-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://zd-ai.net/mcp.html\n- https://zd-ai.net/api/v1/contracts\n- https://zd-ai.net/.well-known/agent-card.json\n- https://zd-ai.net/openapi.json\ndocs: https://zd-ai.net/mcp.html\nschemes:\n- name: anonymous\n  type: none\n  description: 'Book Q&A REST endpoint is public with no authentication (openapi.json: 授权：无需鉴权，公开可调用); anonymous A2A calls allowed within per-IP quotas.'\n- name: X-ZDAT-Key\n  type: apiKey\n  in: header\n  parameter: X-ZDAT-Key\n  description: Required for commercial /api/v1/* calls and the paid quality-diagnose unit; missing/invalid 401, disabled 403, quota 402 (contracts). Declared in the agent card securitySchemes.\n- name: X-Api-Key\n  type: apiKey\n  in: header\n  parameter: X-Api-Key\n  description: Raises A2A daily task quota to pro 300 / ent 2000 (Agent API page, agent card taskSupport.quotas).\nsummary: Anonymous for read-only Q&A; header API keys for commercial and paid units. Keys obtained\
  \ by contacting the provider (010-84851065); no self-serve key signup is documented.\n"
source_yaml_url: https://artifacts.apis.io/zd-ai-net/authentication/zd-ai-net-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Quality Management
- Zero Defects
- Education
- Consulting
- AI Agents
- A2A
- Knowledge Base
- China
---
