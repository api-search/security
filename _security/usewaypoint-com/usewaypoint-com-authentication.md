---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Waypoint Authentication
name_suffix: Authentication
oauth_flows: []
overview: Waypoint declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Waypoint
provider_slug: usewaypoint-com
scheme_count: 1
schemes:
- credential: API key username + password, created under Settings > API keys ('+ Add key') in the workspace.
  description: Waypoint uses a Username and Password pair to authenticate API requests via Basic HTTP Authentication. These are not the same as your Waypoint dashboard login.
  name: basicAuth
  scheme: basic
  type: http
slug: usewaypoint-com-authentication
source_filename: usewaypoint-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://www.usewaypoint.com/docs/api-keys-and-authentication\ndocs: https://www.usewaypoint.com/docs/api-keys-and-authentication\nbase_url: https://live.waypointapi.com\nschemes:\n- name: basicAuth\n  type: http\n  scheme: basic\n  description: 'Waypoint uses a Username and Password pair to authenticate API requests via Basic HTTP Authentication. These are not the same as your Waypoint dashboard login.'\n  credential: API key username + password, created under Settings > API keys ('+ Add key') in the workspace.\ntransport: 'Every request goes over HTTPS and uses content-type: application/json.'\noauth: false\nwebhook_verification:\n  provider: Svix\n  headers: [svix-id, svix-timestamp, svix-signature]\n  docs: https://www.usewaypoint.com/docs/webhooks\n"
source_yaml_url: https://artifacts.apis.io/usewaypoint-com/authentication/usewaypoint-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Email
- Transactional Email
- Email Templates
- Email API
- Developer Tools
- Y Combinator
---
