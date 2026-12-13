---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Singleflo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Singleflo declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Singleflo
provider_slug: singleflo-com
scheme_count: 2
schemes:
- applies_to: local (uvx odoo-assistant) and hosted
  description: The server authenticates to the customer's own Odoo instance with an Odoo API key (ODOO_API_KEY; account passwords are not accepted). Generated in Odoo under Preferences / My Profile -> Account Security -> New API Key. Sent as "Authorization bearer <API_KEY>" on Odoo's JSON-2 API, or as the XML-RPC credential on older versions.
  name: odoo-api-key
  type: apiKey
- access_levels:
  - read
  - standard
  applies_to: hosted
  description: The hosted endpoint (https://odoomcp.singleflo.com/mcp, and /openai/mcp for the ChatGPT directory) is reached through an OAuth flow that lands on a consent page where the user enters the Odoo URL, API key, optional database and login, and chooses access level read or standard. The README says "codex mcp login walks the same OAuth flow and lands on the consent page".
  name: hosted-mcp-oauth
  type: oauth2
slug: singleflo-com-authentication
source_filename: singleflo-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: searched\nsource: https://github.com/singleflo/odoo-assistant-mcp/blob/main/README.md\ndocs: https://github.com/singleflo/odoo-assistant-mcp/blob/main/docs/api-key.md\nschemes:\n- name: odoo-api-key\n  type: apiKey\n  description: The server authenticates to the customer's own Odoo instance with an Odoo API key (ODOO_API_KEY; account passwords are not accepted). Generated in Odoo under Preferences / My Profile -> Account Security -> New API Key. Sent as \"Authorization bearer <API_KEY>\" on Odoo's JSON-2 API, or as the XML-RPC credential on older versions.\n  applies_to: local (uvx odoo-assistant) and hosted\n- name: hosted-mcp-oauth\n  type: oauth2\n  description: The hosted endpoint (https://odoomcp.singleflo.com/mcp, and /openai/mcp for the ChatGPT directory) is reached through an OAuth flow that lands on a consent page where the user enters the Odoo URL, API key, optional database and login, and chooses access level read or standard. The\
  \ README says \"codex mcp login walks the same OAuth flow and lands on the consent page\".\n  applies_to: hosted\n  access_levels: [read, standard]\n"
source_yaml_url: https://artifacts.apis.io/singleflo-com/authentication/singleflo-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- ERP
- CRM
- Odoo
- Invoicing
- WhatsApp
- Lead Management
- MCP
- Small Business
---
