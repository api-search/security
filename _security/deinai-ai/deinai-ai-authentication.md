---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: DeiNai Authentication
name_suffix: Authentication
oauth_flows: []
overview: DeiNai declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: DeiNai
provider_slug: deinai-ai
scheme_count: 3
schemes:
- applies_to: https://api.deinai.ai/v2
  evidence: 'curl example on https://deinai.ai/api-docs: -H "Authorization: Bearer YOUR_API_KEY"'
  name: Creator Data API bearer key
  scheme: bearer
  type: http
- applies_to: https://deinai.ai/mcp
  name: Creator SKILL MCP JWT
  observed:
    message: MCP authentication required
    status: 401
  scheme: bearer
  token_issuance: Created from a signed-in account via POST https://deinai.ai/api/v1/mcp/tokens (user login JWT required); set as DEINAI_MCP_TOKEN for the stdio bridge.
  type: http
- applies_to: https://skill.deinai.ai/mcp and /api/v1
  name: Creator SKILL v2 sk_live_ token
  observed:
    errorCode: TOKEN_REQUIRED
    status: 401
  prefix: sk_live_
  scheme: bearer
  token_issuance: Created in the Skill portal (https://skill.deinai.ai/settings/tokens, POST /api/v1/tokens) using an sk_sess_ session from login; set as SKILL_TOKEN.
  type: http
slug: deinai-ai-authentication
source_filename: deinai-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://deinai.ai/api-docs\n- https://registry.modelcontextprotocol.io/v0/servers?search=deinai\n- https://pypi.org/project/deinai-mcp/\n- https://pypi.org/project/creator-skill-v2/\ndocs: https://deinai.ai/api-docs\nschemes:\n- name: Creator Data API bearer key\n  type: http\n  scheme: bearer\n  applies_to: https://api.deinai.ai/v2\n  evidence: 'curl example on https://deinai.ai/api-docs: -H \"Authorization: Bearer YOUR_API_KEY\"'\n- name: Creator SKILL MCP JWT\n  type: http\n  scheme: bearer\n  applies_to: https://deinai.ai/mcp\n  token_issuance: Created from a signed-in account via POST https://deinai.ai/api/v1/mcp/tokens (user login JWT required); set as DEINAI_MCP_TOKEN for the stdio bridge.\n  observed:\n    status: 401\n    message: MCP authentication required\n- name: Creator SKILL v2 sk_live_ token\n  type: http\n  scheme: bearer\n  prefix: sk_live_\n  applies_to: https://skill.deinai.ai/mcp and /api/v1\n  token_issuance:\
  \ Created in the Skill portal (https://skill.deinai.ai/settings/tokens, POST /api/v1/tokens) using an sk_sess_ session from login; set as SKILL_TOKEN.\n  observed:\n    status: 401\n    errorCode: TOKEN_REQUIRED\nsummary:\n  oauth: false\n  note: No OAuth authorization server is advertised; /.well-known/oauth-* on deinai.ai return the SPA shell and on skill.deinai.ai return 404.\n"
source_yaml_url: https://artifacts.apis.io/deinai-ai/authentication/deinai-ai-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Influencer Marketing
- Creator Economy
- AI Agents
- MCP
- Social Media
- Marketing
---
