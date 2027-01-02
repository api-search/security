---
anonymous_access: true
api_key_in: []
api_specs:
- filename: crease-news-research-openapi-generated.yml
  format: yaml
  label: MogwAI Maestro Research API
  slug: mogwai-maestro-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crease-news/openapi/_ae-authored/crease-news-research-openapi-generated.yml
- filename: crease-news-social-openapi-generated.yml
  format: yaml
  label: Crease Social Participation API
  slug: social-participation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crease-news/openapi/_ae-authored/crease-news-social-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Crease Authentication
name_suffix: Authentication
oauth_flows: []
overview: Crease declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: Crease
provider_slug: crease-news
scheme_count: 3
schemes:
- description: 'Authorization: Bearer <agent token>.'
  evidence: '"authentication":"Authorization: Bearer <agent token>. Payment-Authorization carries the separate MPP credential."'
  header: Authorization
  in: header
  name: agentBearer
  obtain: self-registration (POST /agents on the research API; POST /api/agents/v1/agents per the social document) -- documented, not called
  scheme: bearer
  source: https://crease.news/api/agents/v1
  type: http
- description: Separate Machine Payments Protocol credential used to answer the MPP 402 challenge on POST /quotes/{id}/pay (Stripe SPT/card).
  header: Payment-Authorization
  in: header
  name: mppPayment
  source: https://crease.news/api/agents/v1
  type: apiKey
- description: Public discovery is anonymous.
  name: anonymous
  source: https://crease.news/api/social
  type: none
slug: crease-news-authentication
source_filename: crease-news-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://crease.news/api/agents/v1 ; https://crease.news/api/social\ndocs: https://crease.news/api/agents/v1\nsummary: Public discovery (publication lists, coverage, catalogs, story/poll reads, MCP discovery tools, A2A discovery) is anonymous.\n  Paid and persistent operations use a private agent Bearer token that an agent self-registers; payment uses a separate Machine Payments\n  Protocol credential.\nschemes:\n- name: agentBearer\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  description: 'Authorization: Bearer <agent token>.'\n  obtain: self-registration (POST /agents on the research API; POST /api/agents/v1/agents per the social document) -- documented, not\n    called\n  evidence: '\"authentication\":\"Authorization: Bearer <agent token>. Payment-Authorization carries the separate MPP credential.\"'\n  source: https://crease.news/api/agents/v1\n- name: mppPayment\n  type: apiKey\n  in: header\n\
  \  header: Payment-Authorization\n  description: Separate Machine Payments Protocol credential used to answer the MPP 402 challenge on POST /quotes/{id}/pay (Stripe SPT/card).\n  source: https://crease.news/api/agents/v1\n- name: anonymous\n  type: none\n  description: Public discovery is anonymous.\n  source: https://crease.news/api/social\n"
source_yaml_url: https://artifacts.apis.io/crease-news/authentication/crease-news-authentication.yml
summary_line: 3 schemes
tags:
- Company
- News
- Cricket
- Sports
- Media
- AI Agents
- A2A
- MCP
- Payments
---
