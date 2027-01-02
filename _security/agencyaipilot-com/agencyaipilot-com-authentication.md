---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: AgencyAIPilot Authentication
name_suffix: Authentication
oauth_flows: []
overview: AgencyAIPilot declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: AgencyAIPilot
provider_slug: agencyaipilot-com
scheme_count: 1
schemes:
- description: 'Create a free API key at https://agencyaipilot.com/developers. Pass as Authorization: Bearer aap_... on every request.'
  evidence: https://agencyaipilot.com/.well-known/agent-card.json
  header: 'Authorization: Bearer aap_...'
  key_prefix: aap_
  name: bearer
  scheme: bearer
  type: http
slug: agencyaipilot-com-authentication
source_filename: agencyaipilot-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://agencyaipilot.com/.well-known/agent-card.json\ndocs: https://agencyaipilot.com/faq\nsummary: Bearer API keys prefixed aap_, created in the login-gated developer portal; keys support expiry dates and per-key rate limits.\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  key_prefix: aap_\n  header: 'Authorization: Bearer aap_...'\n  description: 'Create a free API key at https://agencyaipilot.com/developers. Pass as Authorization: Bearer aap_... on every request.'\n  evidence: https://agencyaipilot.com/.well-known/agent-card.json\nunauthenticated:\n- name: referrals-public generate\n  note: Agent card states \"Get a code at POST /referrals-public/generate — no auth required.\"\n  evidence: https://agencyaipilot.com/.well-known/agent-card.json\n"
source_yaml_url: https://artifacts.apis.io/agencyaipilot-com/authentication/agencyaipilot-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- A2A
- Marketing Automation
- Content Generation
- Analytics
- Agencies
- JSON-RPC
---
