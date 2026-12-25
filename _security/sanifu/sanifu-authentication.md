---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Sanifu Authentication
name_suffix: Authentication
oauth_flows: []
overview: Sanifu declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Sanifu
provider_slug: sanifu
scheme_count: 2
schemes:
- applies_to: Custom Inbound API Event (on_webhook_received) generated endpoint
  description: '"Optional API key authentication for secure webhook access". The header or parameter name is not stated in the docs; the endpoint and key are shown in the webhook setup inside the app.'
  name: webhook-api-key
  required: false
  type: apiKey
- applies_to: Custom Inbound API Event generated endpoint
  description: '"IP whitelist support for additional security".'
  name: ip-allowlist
  type: network
slug: sanifu-authentication
source_filename: sanifu-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.sanifu.ai/docs/generated/components/catalogue/triggers/webhook/on_webhook_received/OnWebhookReceivedModel\ndocs: https://docs.sanifu.ai/docs/generated/components/catalogue/triggers/webhook/on_webhook_received/OnWebhookReceivedModel\nschemes:\n- name: webhook-api-key\n  type: apiKey\n  applies_to: Custom Inbound API Event (on_webhook_received) generated endpoint\n  description: '\"Optional API key authentication for secure webhook access\". The header or parameter name is not stated in the docs; the endpoint and key are shown in the webhook setup inside the app.'\n  required: false\n- name: ip-allowlist\n  type: network\n  applies_to: Custom Inbound API Event generated endpoint\n  description: '\"IP whitelist support for additional security\".'\nnote: 'Sanifu publishes no general platform API, so there is no public API authentication scheme. Outbound credentials used by automations (API keys, OAuth 2.0 connections,\
  \ Nango connections, Sanifu Direct managed connections) are stored as Credentials and referenced by name ({\"credential\": \"name\"}); revealing values needs the credential.reveal permission (https://docs.sanifu.ai/docs/security/credentials, https://docs.sanifu.ai/docs/integrations/overview).'\n"
source_yaml_url: https://artifacts.apis.io/sanifu/authentication/sanifu-authentication.yml
summary_line: 2 schemes
tags:
- Company
- AI Automation
- Workflow Automation
- Agencies
- Consultants
- Data Apps
- Marketplace
- Y Combinator
---
