---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lightmeter-attention-api-openapi.yml
  format: yaml
  label: Lightmeter Attention API
  slug: lightmeter-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-attention-api-openapi.yml
- filename: lightmeter-billing-api-openapi.yml
  format: yaml
  label: Lightmeter Billing API
  slug: lightmeter-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-billing-api-openapi.yml
- filename: lightmeter-blocklists-api-openapi.yml
  format: yaml
  label: Lightmeter Blocklists API
  slug: lightmeter-blocklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-blocklists-api-openapi.yml
- filename: lightmeter-campaign-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Campaign Analytics API
  slug: lightmeter-campaign-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-campaign-analytics-api-openapi.yml
- filename: lightmeter-campaigns-api-openapi.yml
  format: yaml
  label: Lightmeter Campaigns API
  slug: lightmeter-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-campaigns-api-openapi.yml
- filename: lightmeter-creative-api-openapi.yml
  format: yaml
  label: Lightmeter Creative API
  slug: lightmeter-creative-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-creative-api-openapi.yml
- filename: lightmeter-crm-integration-api-openapi.yml
  format: yaml
  label: Lightmeter Crm Integration API
  slug: lightmeter-crm-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-crm-integration-api-openapi.yml
- filename: lightmeter-lead-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Lead Analytics API
  slug: lightmeter-lead-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-lead-analytics-api-openapi.yml
- filename: lightmeter-leads-api-openapi.yml
  format: yaml
  label: Lightmeter Leads API
  slug: lightmeter-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-leads-api-openapi.yml
- filename: lightmeter-lens-api-openapi.yml
  format: yaml
  label: Lightmeter Lens API
  slug: lightmeter-lens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-lens-api-openapi.yml
- filename: lightmeter-organization-analytics-api-openapi.yml
  format: yaml
  label: Lightmeter Organization Analytics API
  slug: lightmeter-organization-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-organization-analytics-api-openapi.yml
- filename: lightmeter-qualification-api-openapi.yml
  format: yaml
  label: Lightmeter Qualification API
  slug: lightmeter-qualification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-qualification-api-openapi.yml
- filename: lightmeter-reports-api-openapi.yml
  format: yaml
  label: Lightmeter Reports API
  slug: lightmeter-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-reports-api-openapi.yml
- filename: lightmeter-sending-status-api-openapi.yml
  format: yaml
  label: Lightmeter Sending Status API
  slug: lightmeter-sending-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-sending-status-api-openapi.yml
- filename: lightmeter-settings-api-openapi.yml
  format: yaml
  label: Lightmeter Settings API
  slug: lightmeter-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-settings-api-openapi.yml
- filename: lightmeter-slack-integration-api-openapi.yml
  format: yaml
  label: Lightmeter Slack Integration API
  slug: lightmeter-slack-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-slack-integration-api-openapi.yml
- filename: lightmeter-unibox-api-openapi.yml
  format: yaml
  label: Lightmeter Unibox API
  slug: lightmeter-unibox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightmeter/openapi/lightmeter-unibox-api-openapi.yml
auth_types:
- http
- oauth2
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Lightmeter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Lightmeter secures its APIs with http and oauth2 across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Lightmeter
provider_slug: lightmeter
scheme_count: 2
schemes:
- bearerFormat: Organization API Key
  description: 'Organization API key. Example: `Bearer pa_org_abc123...`'
  docs_quote: 'All API endpoints require authentication using Organization API Keys. Include your API key in the Authorization header: Authorization: Bearer your_api_key_here'
  name: bearerAuth
  provisioning: If you haven't already received API access, please request it from your account manager.
  scheme: bearer
  scope_note: API keys are scoped to your organization and provide access to all endpoints your account has permissions for.
  sources:
  - openapi/lightmeter-analytics-openapi.yml
  - openapi/lightmeter-campaigns-openapi.yml
  - openapi/lightmeter-leads-openapi.yml
  - openapi/lightmeter-qualification-openapi.yml
  - openapi/lightmeter-settings-crm-lists-openapi.yml
  - openapi/lightmeter-unibox-openapi.yml
  type: http
- description: OAuth sign-in with your Lightmeter account. You do not need to copy or store an API key.
  docs: https://docs.lightmeter.io/mcp.html
  name: mcpOAuth
  scopes:
  - read
  - write
  sources:
  - https://docs.lightmeter.io/mcp.html
  surface: mcp
  type: oauth2
slug: lightmeter-authentication
source_filename: lightmeter-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://docs.lightmeter.io/api.html\ndocs: https://docs.lightmeter.io/api.html\nsummary:\n  types:\n  - http\n  - oauth2\n  note: REST APIs use an Organization API key as a Bearer token; the remote MCP server (https://mcp.lightmeter.io/mcp) uses OAuth sign-in with a Lightmeter account and no API key.\nschemes:\n- name: bearerAuth\n  type: http\n  scheme: bearer\n  bearerFormat: Organization API Key\n  description: 'Organization API key. Example: `Bearer pa_org_abc123...`'\n  docs_quote: 'All API endpoints require authentication using Organization API Keys. Include your API key in the Authorization header: Authorization: Bearer your_api_key_here'\n  provisioning: \"If you haven't already received API access, please request it from your account manager.\"\n  scope_note: API keys are scoped to your organization and provide access to all endpoints your account has permissions for.\n  sources:\n  - openapi/lightmeter-analytics-openapi.yml\n\
  \  - openapi/lightmeter-campaigns-openapi.yml\n  - openapi/lightmeter-leads-openapi.yml\n  - openapi/lightmeter-qualification-openapi.yml\n  - openapi/lightmeter-settings-crm-lists-openapi.yml\n  - openapi/lightmeter-unibox-openapi.yml\n- name: mcpOAuth\n  type: oauth2\n  surface: mcp\n  description: OAuth sign-in with your Lightmeter account. You do not need to copy or store an API key.\n  scopes:\n  - read\n  - write\n  docs: https://docs.lightmeter.io/mcp.html\n  sources:\n  - https://docs.lightmeter.io/mcp.html\n"
source_yaml_url: https://artifacts.apis.io/lightmeter/authentication/lightmeter-authentication.yml
summary_line: http/oauth2 · 2 schemes
tags:
- Company
- Email
- Email Deliverability
- Sales Outreach
- Cold Email
- Sales Engagement
- MCP
---
