---
anonymous_access: false
api_key_in: []
api_specs:
- filename: newsgenie-ai-openapi-generated.yml
  format: yaml
  label: MogwAI News & Intelligence Agent API
  slug: mogwai-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/newsgenie-ai/openapi/_ae-authored/newsgenie-ai-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: NewsGenie Authentication
name_suffix: Authentication
oauth_flows: []
overview: NewsGenie declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: NewsGenie
provider_slug: newsgenie-ai
scheme_count: 2
schemes:
- header: Authorization
  name: Agent token
  obtain: POST https://mogwai.newsgenie.ai/api/agents/v1/agents with a self-reported name and optional organization, website and software; returns a private token
  required_for: quotes, negotiation, preview status/terms acceptance, paid delivery; anonymous access covers publication discovery and a bounded preview evaluation
  scheme: bearer
  type: http
- description: Machine Payments Protocol credential (Stripe Shared Payment Token) supplied when retrying the quote payUrl after an HTTP 402 challenge
  in: header
  name: Payment-Authorization
  type: apiKey
slug: newsgenie-ai-authentication
source_filename: newsgenie-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: MogwAI authentication\ngenerated: '2026-12-24'\nmethod: searched\nsource: https://mogwai.newsgenie.ai/agents/\ndocs: https://mogwai.newsgenie.ai/agents/\nschemes:\n- type: http\n  scheme: bearer\n  name: Agent token\n  header: Authorization\n  obtain: POST https://mogwai.newsgenie.ai/api/agents/v1/agents with a self-reported name and optional organization, website and software; returns a private token\n  required_for: quotes, negotiation, preview status/terms acceptance, paid delivery; anonymous access covers publication discovery and a bounded preview evaluation\n- type: apiKey\n  in: header\n  name: Payment-Authorization\n  description: Machine Payments Protocol credential (Stripe Shared Payment Token) supplied when retrying the quote payUrl after an HTTP 402 challenge\nnon_interactive: true\nself_service: true\n"
source_yaml_url: https://artifacts.apis.io/newsgenie-ai/authentication/newsgenie-ai-authentication.yml
summary_line: 2 schemes
tags:
- Company
- News
- Media
- Publishing
- Artificial Intelligence
- MCP
- Agents
- Content Moderation
- Media Bias
- Content Licensing
---
