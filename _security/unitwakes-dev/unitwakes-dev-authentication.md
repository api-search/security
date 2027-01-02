---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Unit Authentication
name_suffix: Authentication
oauth_flows: []
overview: Unit declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Unit
provider_slug: unitwakes-dev
scheme_count: 2
schemes:
- applies_to:
  - https://cron.unitwakes.dev/mcp
  - https://cron.unitwakes.dev/api
  - https://unitwakes.dev/mcp
  - https://uptime.unitwakes.dev/mcp
  evidence: 'llms.txt: "public, no key"; cron-mcp README: "no key, no sign-up"'
  name: none
  type: none
- applies_to:
  - unit-mail (https://{inbox_host}/mcp)
  - lastping (https://{lastping_host}/mcp)
  evidence: 'llms.txt: unit-mail "Bearer token", lastping "Bearer key" -- secrets the operator sets when deploying their own instance'
  name: bearer (self-hosted only)
  scheme: bearer
  type: http
slug: unitwakes-dev-authentication
source_filename: unitwakes-dev-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://unitwakes.dev/llms.txt\n- https://github.com/unitwakes/cron-mcp\n- https://github.com/unitwakes/unit-mail\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - https://cron.unitwakes.dev/mcp\n  - https://cron.unitwakes.dev/api\n  - https://unitwakes.dev/mcp\n  - https://uptime.unitwakes.dev/mcp\n  evidence: 'llms.txt: \"public, no key\"; cron-mcp README: \"no key, no sign-up\"'\n- name: bearer (self-hosted only)\n  type: http\n  scheme: bearer\n  applies_to:\n  - unit-mail (https://{inbox_host}/mcp)\n  - lastping (https://{lastping_host}/mcp)\n  evidence: 'llms.txt: unit-mail \"Bearer token\", lastping \"Bearer key\" -- secrets the operator sets when deploying\n    their own instance'\nnote: The hosted public surfaces require no credentials. Bearer auth applies only to instances you deploy yourself.\n"
source_yaml_url: https://artifacts.apis.io/unitwakes-dev/authentication/unitwakes-dev-authentication.yml
summary_line: 2 schemes
tags:
- MCP
- Cron
- Scheduling
- Timezone
- AI Agents
- Developer Tools
- Open Source
---
