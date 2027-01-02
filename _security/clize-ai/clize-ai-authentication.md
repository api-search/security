---
anonymous_access: false
api_key_in: []
api_specs:
- filename: clize-ai-openapi-generated.yml
  format: yaml
  label: Clize Transactional Email API
  slug: clize-email-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clize-ai/openapi/_ae-authored/clize-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Clize Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clize declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Clize
provider_slug: clize-ai
scheme_count: 2
schemes:
- description: Issued with clize email key create --name <n> --scope read,send --address <addr>; read and/or send, limited to an address or a domain. A send-scoped key is valid on exactly one endpoint, POST /v1/email/send.
  format: clize_sk_…
  name: Scoped API key
  revocation: clize email key revoke <id>
  scheme: bearer
  type: http
- description: clize login opens browser authorization (GitHub / Google / email); clize login --token clize_… for CI and headless machines; CLIZE_API_KEY for servers.
  name: CLI login
  type: other
slug: clize-ai-authentication
source_filename: clize-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Clize authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource:\n- https://clize.ai/docs/commands/\n- https://clize.ai/inbox/replit/\nschemes:\n- type: http\n  scheme: bearer\n  name: Scoped API key\n  format: clize_sk_…\n  description: Issued with clize email key create --name <n> --scope read,send --address <addr>; read and/or send, limited to an address or a domain. A send-scoped key is valid on exactly one endpoint, POST /v1/email/send.\n  revocation: clize email key revoke <id>\n- type: other\n  name: CLI login\n  description: clize login opens browser authorization (GitHub / Google / email); clize login --token clize_… for CI and headless machines; CLIZE_API_KEY for servers.\ndocs: https://clize.ai/docs/commands/\n"
source_yaml_url: https://artifacts.apis.io/clize-ai/authentication/clize-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Agents
- MCP
- CLI
- Email
- Domains
- Web Hosting
- Payments
- Media Generation
- SEO
---
