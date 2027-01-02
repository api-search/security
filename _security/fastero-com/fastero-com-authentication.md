---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Fastero Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fastero declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Fastero
provider_slug: fastero-com
scheme_count: 2
schemes:
- applies_to: https://api.fastero.com/api/v1/mcp
  authorization_server: https://api.fastero.com
  dynamic_client_registration: true
  evidence: https://api.fastero.com/.well-known/oauth-authorization-server
  registration_endpoint: https://api.fastero.com/api/v1/oauth/register
  type: oauth2
- applies_to: https://api.fastero.com/api/v1/mcp
  description: AI Agent Access key (prefix fst_pat_) sent as "Authorization Bearer"; keys expire in 90 days or less.
  evidence: https://fastero.com/docs/connect-claude-mcp
  scheme: bearer
  type: http
slug: fastero-com-authentication
source_filename: fastero-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Fastero authentication\ngenerated: '2026-12-21'\nmethod: searched\nsource: https://api.fastero.com/.well-known/oauth-authorization-server\ndocs: https://fastero.com/docs/connect-claude-mcp\nschemes:\n- type: oauth2\n  applies_to: https://api.fastero.com/api/v1/mcp\n  authorization_server: https://api.fastero.com\n  registration_endpoint: https://api.fastero.com/api/v1/oauth/register\n  dynamic_client_registration: true\n  evidence: https://api.fastero.com/.well-known/oauth-authorization-server\n- type: http\n  scheme: bearer\n  applies_to: https://api.fastero.com/api/v1/mcp\n  description: AI Agent Access key (prefix fst_pat_) sent as \"Authorization Bearer\"; keys expire in 90 days or less.\n  evidence: https://fastero.com/docs/connect-claude-mcp\n"
source_yaml_url: https://artifacts.apis.io/fastero-com/authentication/fastero-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- Data Platform
- Agents
- Dashboards
- Streamlit
---
