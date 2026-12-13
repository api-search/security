---
anonymous_access: false
api_key_in: []
auth_types: []
description: The DeskMonitor API uses a simple API key that is sent as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: TheDeskMonitor Authentication
name_suffix: Authentication
oauth_flows: []
overview: TheDeskMonitor declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: TheDeskMonitor
provider_slug: thedeskmonitor-com
scheme_count: 1
schemes:
- evidence: Use key dm_demo_public → explores a synthetic company (8 employees, 3 teams, 3 projects).
  header: Authorization
  how_to_obtain: Generate a dm_demo_public key for demo mode or a dm_live_* key in Settings > API Keys after signing in.
  location: header
  name: API Key
  type: http-bearer
slug: thedeskmonitor-com-authentication
source_filename: thedeskmonitor-com-authentication.yml
source_heading: Authentication Profile
source_url: https://thedeskmonitor.com/integrations/ai-connect
source_yaml: "generated: '2026-11-26'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://thedeskmonitor.com/integrations/ai-connect\nsources:\n- https://thedeskmonitor.com/integrations/ai-connect\ndescription: The DeskMonitor API uses a simple API key that is sent as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: Use key dm_demo_public → explores a synthetic company (8 employees, 3 teams, 3 projects).\n  location: header\n  header: Authorization\n  how_to_obtain: Generate a dm_demo_public key for demo mode or a dm_live_* key in Settings > API Keys after signing in.\ndocs: https://thedeskmonitor.com/integrations/ai-connect\n"
source_yaml_url: https://artifacts.apis.io/thedeskmonitor-com/authentication/thedeskmonitor-com-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Workforce
- Productivity
- Cost Intelligence
- Remote Teams
---
