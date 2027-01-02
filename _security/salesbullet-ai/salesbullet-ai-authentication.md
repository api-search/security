---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: salesbullet-ai-bulk-api-openapi.yml
  format: yaml
  label: SalesBullet Bulk API
  slug: salesbullet-ai-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-bulk-api-openapi.yml
- filename: salesbullet-ai-campaigns-api-openapi.yml
  format: yaml
  label: SalesBullet Campaigns API
  slug: salesbullet-ai-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-campaigns-api-openapi.yml
- filename: salesbullet-ai-contacts-api-openapi.yml
  format: yaml
  label: SalesBullet Contacts API
  slug: salesbullet-ai-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-contacts-api-openapi.yml
- filename: salesbullet-ai-do-not-contact-list-api-openapi.yml
  format: yaml
  label: SalesBullet Do-not-contact list API
  slug: salesbullet-ai-do-not-contact-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-do-not-contact-list-api-openapi.yml
- filename: salesbullet-ai-leads-api-openapi.yml
  format: yaml
  label: SalesBullet Leads API
  slug: salesbullet-ai-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-leads-api-openapi.yml
- filename: salesbullet-ai-linkedin-posts-api-openapi.yml
  format: yaml
  label: SalesBullet LinkedIn posts API
  slug: salesbullet-ai-linkedin-posts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-linkedin-posts-api-openapi.yml
- filename: salesbullet-ai-lists-api-openapi.yml
  format: yaml
  label: SalesBullet Lists API
  slug: salesbullet-ai-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-lists-api-openapi.yml
- filename: salesbullet-ai-verify-api-openapi.yml
  format: yaml
  label: SalesBullet Verify API
  slug: salesbullet-ai-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-verify-api-openapi.yml
- filename: salesbullet-ai-webhook-subscriptions-api-openapi.yml
  format: yaml
  label: SalesBullet Webhook subscriptions API
  slug: salesbullet-ai-webhook-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-webhook-subscriptions-api-openapi.yml
- filename: salesbullet-ai-account-api-openapi.yml
  format: yaml
  label: SalesBullet Account API
  slug: salesbullet-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/salesbullet-ai/openapi/salesbullet-ai-account-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SalesBullet Authentication
name_suffix: Authentication
oauth_flows: []
overview: SalesBullet secures its APIs with apiKey across 1 declared security scheme, as derived from its OpenAPI definitions.
provider_name: SalesBullet
provider_slug: salesbullet-ai
scheme_count: 1
schemes:
- in: header
  name: ApiKey
  parameter: X-API-Key
  sources:
  - openapi/salesbullet-ai-email-verifier-openapi.yml
  - openapi/salesbullet-ai-openapi.yml
  type: apiKey
slug: salesbullet-ai-authentication
source_filename: salesbullet-ai-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/salesbullet-ai-email-verifier-openapi.yml, openapi/salesbullet-ai-openapi.yml\n- https://salesbullet.ai/Help/account/api-and-mcp\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: ApiKey\n  type: apiKey\n  in: header\n  parameter: X-API-Key\n  sources:\n  - openapi/salesbullet-ai-email-verifier-openapi.yml\n  - openapi/salesbullet-ai-openapi.yml\ndocs: https://salesbullet.ai/Help/account/api-and-mcp\nnotes:\n- SalesBullet API keys are made only by the workspace owner, shown once, and listed by their first characters; Revoke stops a key at once. A key works as the person who made it, in that workspace, and stops if they leave or the account moves to Free.\n- 'Example key prefix in the docs: sb_ (curl ... -H \"X-API-Key: sb_your_key\").'\n- MCP clients that cannot set headers use a per-key MCP link (https://salesbullet.ai/k/your-key/mcp, https://verifier.salesbullet.ai/k/your-key/mcp) --\
  \ the key is embedded in the URL.\n- 'No OAuth: /.well-known/oauth-protected-resource returns 404 on the verifier host.'\ndocs_verifier: https://verifier.salesbullet.ai/Help/api-and-webhooks/api-keys\n"
source_yaml_url: https://artifacts.apis.io/salesbullet-ai/authentication/salesbullet-ai-authentication.yml
summary_line: apiKey · 1 scheme
tags:
- Company
- Sales
- Lead Generation
- Email Verification
- Email Outreach
- B2B Data
- MCP
- Webhook
---
