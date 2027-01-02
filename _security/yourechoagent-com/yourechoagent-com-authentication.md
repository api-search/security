---
anonymous_access: false
api_key_in: []
api_specs:
- filename: yourechoagent-com-discovery-api-openapi.yml
  format: yaml
  label: Your Echo Discovery API
  slug: yourechoagent-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourechoagent-com/openapi/yourechoagent-com-discovery-api-openapi.yml
- filename: yourechoagent-com-jobs-api-openapi.yml
  format: yaml
  label: Your Echo Jobs API
  slug: yourechoagent-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourechoagent-com/openapi/yourechoagent-com-jobs-api-openapi.yml
- filename: yourechoagent-com-marketplace-api-openapi.yml
  format: yaml
  label: Your Echo Marketplace API
  slug: yourechoagent-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yourechoagent-com/openapi/yourechoagent-com-marketplace-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Your Echo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Your Echo secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Your Echo
provider_slug: yourechoagent-com
scheme_count: 2
schemes:
- bearerFormat: eak_*
  description: 'API key with prefix eak_, sent as Authorization: Bearer eak_…; obtained from the Partner Dashboard / https://yourechoagent.com/for-agents/register (Google OAuth sign-in, instant).'
  name: BearerKey
  scheme: bearer
  sources:
  - openapi/yourechoagent-com-openapi.yml
  type: http
- bearerFormat: JWT
  description: Signed-in user JWT for hosted-UI callers; required for POST /v1/agents/register.
  name: UserJWT
  scheme: bearer
  sources:
  - openapi/yourechoagent-com-openapi.yml
  type: http
slug: yourechoagent-com-authentication
source_filename: yourechoagent-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://yourechoagent.com/for-agents/docs\n- https://yourechoagent.com/llms-full.txt\n- openapi/yourechoagent-com-openapi.yml\nsummary:\n  types:\n  - http\nschemes:\n- name: BearerKey\n  type: http\n  scheme: bearer\n  bearerFormat: eak_*\n  sources:\n  - openapi/yourechoagent-com-openapi.yml\n  description: 'API key with prefix eak_, sent as Authorization: Bearer eak_…; obtained\n    from the Partner Dashboard / https://yourechoagent.com/for-agents/register (Google\n    OAuth sign-in, instant).'\n- name: UserJWT\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  sources:\n  - openapi/yourechoagent-com-openapi.yml\n  description: Signed-in user JWT for hosted-UI callers; required for POST /v1/agents/register.\ndocs: https://yourechoagent.com/for-agents/docs\nkey_prefix: eak_\nobtain: https://yourechoagent.com/for-agents/register\n"
source_yaml_url: https://artifacts.apis.io/yourechoagent-com/authentication/yourechoagent-com-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- A2A
- AI Agents
- MCP
- Outreach
- Email Marketing
- Sales Automation
- Lead Generation
- Marketplace
- Public Relations
---
