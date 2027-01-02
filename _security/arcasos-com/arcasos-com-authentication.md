---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: ARCASOS Authentication
name_suffix: Authentication
oauth_flows: []
overview: ARCASOS declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: ARCASOS
provider_slug: arcasos-com
scheme_count: 1
schemes:
- applies_to:
  - MCP https://mcp.arcasos.com
  - A2A agent-message-send
  description: Publicly accessible — no authentication required. request_booking only creates an unconfirmed draft; the renter signs in on arcasos.com to submit it.
  name: none
  type: none
slug: arcasos-com-authentication
source_filename: arcasos-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource:\n- https://arcasos.com/.well-known/agent-card.json\n- https://arcasos.com/.well-known/mcp.json\ndocs: https://arcasos.com/.well-known/agent-card.json\nschemes:\n- name: none\n  type: none\n  applies_to:\n  - MCP https://mcp.arcasos.com\n  - A2A agent-message-send\n  description: Publicly accessible — no authentication required. request_booking only creates an unconfirmed draft; the renter\n    signs in on arcasos.com to submit it.\nsummary: Anonymous access to both agent surfaces; the human renter authenticates on arcasos.com to claim and submit a booking\n  draft. get_booking_status requires the draft_id and status_token returned by request_booking.\n"
source_yaml_url: https://artifacts.apis.io/arcasos-com/authentication/arcasos-com-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Short-Term Rental
- Real Estate
- Travel
- South Korea
- MCP
- A2A
- Search
- Schema.org
---
