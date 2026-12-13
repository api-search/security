---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Artisan Authentication
name_suffix: Authentication
oauth_flows: []
overview: Artisan declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Artisan
provider_slug: artisan
scheme_count: 2
schemes:
- applies_to: https://api.artisan.co/v1/webhooks/campaign/{campaign_id}
  description: When a campaign uses Webhook as its data source, Artisan generates a unique Endpoint URL and an API Key for authentication, shown on the Targeting tab under Webhook configuration; the key can be regenerated at any time.
  key_prefix_example: sk_live_...
  location: null
  name: Campaign webhook API key
  note: The docs do not state the header or parameter that carries the key; the dashboard supplies a cURL snippet. 401 = Invalid or missing API key.
  type: apiKey
- applies_to: https://www.artisan.co/mcp
  description: No authentication required (https://www.artisan.co/llms.txt).
  name: Content MCP
  type: none
slug: artisan-authentication
source_filename: artisan-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: searched\nsource: https://support.artisan.co/webhook-documentation\ndocs: https://support.artisan.co/webhook-documentation\nschemes:\n- name: Campaign webhook API key\n  type: apiKey\n  applies_to: https://api.artisan.co/v1/webhooks/campaign/{campaign_id}\n  description: When a campaign uses Webhook as its data source, Artisan generates a unique Endpoint URL and an API Key for authentication, shown on the Targeting tab under Webhook configuration; the key can be regenerated at any time.\n  key_prefix_example: sk_live_...\n  location: null\n  note: The docs do not state the header or parameter that carries the key; the dashboard supplies a cURL snippet. 401 = Invalid or missing API key.\n- name: Content MCP\n  type: none\n  applies_to: https://www.artisan.co/mcp\n  description: No authentication required (https://www.artisan.co/llms.txt).\n"
source_yaml_url: https://artifacts.apis.io/artisan/authentication/artisan-authentication.yml
summary_line: 2 schemes
tags:
- Outbound Sales
- Inbound Sales
- B2B Lead Generation
- CRM Integration
- Artificial Intelligence
- AI Agents
- Sales Automation
- Webhook
- MCP
---
