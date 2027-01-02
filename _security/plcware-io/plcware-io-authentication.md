---
anonymous_access: true
api_key_in: []
api_specs:
- filename: plcware-io-openapi-generated.yml
  format: yaml
  label: PLCWare TIA Openness API
  slug: plcware-tia-openness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plcware-io/openapi/_ae-authored/plcware-io-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: PLCWare Authentication
name_suffix: Authentication
oauth_flows: []
overview: PLCWare declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: PLCWare
provider_slug: plcware-io
scheme_count: 1
schemes:
- description: Requests carry no credential. The app is free to download but requires a license to run — without one, every endpoint except GET /health returns 403 license_required. The license key is pasted into the tray app (stored encrypted with Windows DPAPI). "The license activates the server; it does not identify who calls it. Control access with a firewall or VPN."
  name: host license activation
  type: none
slug: plcware-io-authentication
source_filename: plcware-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource:\n- https://plcware.io/en/docs/getting-started\n- https://plcware.io/en/docs/connect-ai-assistant-mcp\ndocs: https://plcware.io/en/docs/getting-started\nschemes:\n- type: none\n  name: host license activation\n  description: Requests carry no credential. The app is free to download but requires a license to run — without one, every endpoint except GET /health returns 403 license_required. The license key is pasted into the tray app (stored encrypted with Windows DPAPI). \"The license activates the server; it does not identify who calls it. Control access with a firewall or VPN.\"\nnetwork_access: serve listens on localhost by default; remote access requires binding 0.0.0.0 and opening the firewall port.\n"
source_yaml_url: https://artifacts.apis.io/plcware-io/authentication/plcware-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Industrial Automation
- PLC
- Siemens TIA Portal
- MCP
- AI Agents
- Manufacturing
- Desktop API
---
