---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods for QueryInbox as described on the documentation page.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: QueryInbox Authentication
name_suffix: Authentication
oauth_flows: []
overview: QueryInbox declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QueryInbox
provider_slug: queryinbox-com
scheme_count: 2
schemes:
- evidence: API key clients use the URL and Authorization header shown below.
  header: Authorization
  location: header
  name: API Key
  type: apiKey
- evidence: Connect plugins with OAuth, or configure an API key for API clients.
  name: OAuth
  type: oauth2
slug: queryinbox-com-authentication
source_filename: queryinbox-com-authentication.yml
source_heading: Authentication Profile
source_url: https://queryinbox.com/docs
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://queryinbox.com/docs\nsources:\n- https://queryinbox.com/docs\ndescription: Authentication methods for QueryInbox as described on the documentation page.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: API key clients use the URL and Authorization header shown below.\n  location: header\n  header: Authorization\n- type: oauth2\n  name: OAuth\n  evidence: Connect plugins with OAuth, or configure an API key for API clients.\ndocs: https://queryinbox.com/docs\n"
source_yaml_url: https://artifacts.apis.io/queryinbox-com/authentication/queryinbox-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Analytics
- Dashboards
- Google
- MCP
---
