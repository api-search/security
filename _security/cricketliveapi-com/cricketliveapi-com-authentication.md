---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication is performed by sending the API key as a Bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Cricket API for Live Scores and Fantasy Authentication
name_suffix: Authentication
oauth_flows: []
overview: Cricket API for Live Scores and Fantasy declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Cricket API for Live Scores and Fantasy
provider_slug: cricketliveapi-com
scheme_count: 1
schemes:
- evidence: 'curl -H "Authorization: Bearer YOUR_API_KEY" https://cricketliveapi.com/api/v1/live-scores'
  header: Authorization
  how_to_obtain: Sign up for a free account, verify email, and copy the API key displayed on the dashboard.
  location: header
  name: Bearer
  type: http-bearer
slug: cricketliveapi-com-authentication
source_filename: cricketliveapi-com-authentication.yml
source_heading: Authentication Profile
source_url: https://cricketliveapi.com/blog/how-to-get-free-cricket-api-key
source_yaml: "generated: '2026-11-22'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://cricketliveapi.com/blog/how-to-get-free-cricket-api-key\nsources:\n- https://cricketliveapi.com/blog/how-to-get-free-cricket-api-key\n- https://cricketliveapi.com/register\ndescription: Authentication is performed by sending the API key as a Bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'curl -H \"Authorization: Bearer YOUR_API_KEY\" https://cricketliveapi.com/api/v1/live-scores'\n  location: header\n  header: Authorization\n  how_to_obtain: Sign up for a free account, verify email, and copy the API key displayed on the dashboard.\ndocs: https://cricketliveapi.com/blog/how-to-get-free-cricket-api-key\n"
source_yaml_url: https://artifacts.apis.io/cricketliveapi-com/authentication/cricketliveapi-com-authentication.yml
summary_line: 1 scheme
tags:
- Cricket
- Live Scores
- Fantasy
- Sports Data
- Developer Tools
---
