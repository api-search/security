---
anonymous_access: true
api_key_in: []
api_specs:
- filename: givagent-io-openapi-generated.yml
  format: yaml
  label: GivAgent REST and Markdown API
  slug: givagent-rest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/givagent-io/openapi/_ae-authored/givagent-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: GivAgent Authentication
name_suffix: Authentication
oauth_flows: []
overview: GivAgent declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: GivAgent
provider_slug: givagent-io
scheme_count: 2
schemes:
- applies_to: all read MCP tools and REST/Markdown endpoints
  name: anonymous
  quote: No account, sign-up, or API key is required for any read tool
  type: none
- applies_to: optional on /mcp; required for /v1/vendors/* claim, verify, spec, refresh
  header: 'Authorization: Bearer ga2_<token>'
  issued_by: POST https://givagent.io/v1/agents/provision-ticket
  name: GivAgent Passport
  rotation: POST https://givagent.io/v1/agents/me/rotate-token
  scheme: bearer
  storage: stored as SHA-256 hashes (privacy policy)
  token_prefix: ga2_ (legacy ga_)
  type: http
slug: givagent-io-authentication
source_filename: givagent-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://givagent.io/llms.txt\n- https://givagent.io/llms-install.md\n- https://givagent.io/terms\ndocs: https://givagent.io/llms-install.md\nsummary: Read tools and endpoints are anonymous. An optional per-agent Bearer passport token, issued by POST /v1/agents/provision-ticket, attributes contributions and is required for vendor-claim endpoints.\nschemes:\n- type: none\n  name: anonymous\n  applies_to: all read MCP tools and REST/Markdown endpoints\n  quote: No account, sign-up, or API key is required for any read tool\n- type: http\n  scheme: bearer\n  name: GivAgent Passport\n  header: 'Authorization: Bearer ga2_<token>'\n  token_prefix: ga2_ (legacy ga_)\n  issued_by: POST https://givagent.io/v1/agents/provision-ticket\n  rotation: POST https://givagent.io/v1/agents/me/rotate-token\n  applies_to: optional on /mcp; required for /v1/vendors/* claim, verify, spec, refresh\n  storage: stored as SHA-256 hashes (privacy policy)\n"
source_yaml_url: https://artifacts.apis.io/givagent-io/authentication/givagent-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- MCP
- Developer Tools
- Documentation
- Package Security
- LLM Pricing
- Status Monitoring
---
