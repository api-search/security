---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication schemes for SocialSwarm
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SocialSwarm Authentication
name_suffix: Authentication
oauth_flows: []
overview: SocialSwarm declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SocialSwarm
provider_slug: socialswarm-si
scheme_count: 1
schemes:
- evidence: 'Your user can create a scoped, expiring access token at https://socialswarm.si/app/agents. Configure Authorization: Bearer TOKEN in the client''s secret/header settings.'
  header: Authorization
  how_to_obtain: Create a scoped, expiring access token at https://socialswarm.si/app/agents
  location: header
  name: Bearer
  type: http-bearer
slug: socialswarm-si-authentication
source_filename: socialswarm-si-authentication.yml
source_heading: Authentication Profile
source_url: https://socialswarm.si/agents
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://socialswarm.si/agents\nsources:\n- https://socialswarm.si/agents\n- https://socialswarm.si/agents/start.md\ndescription: Authentication schemes for SocialSwarm\nschemes:\n- type: http-bearer\n  name: Bearer\n  evidence: 'Your user can create a scoped, expiring access token at https://socialswarm.si/app/agents. Configure Authorization: Bearer TOKEN\n    in the client''s secret/header settings.'\n  location: header\n  header: Authorization\n  how_to_obtain: Create a scoped, expiring access token at https://socialswarm.si/app/agents\ndocs: https://socialswarm.si/agents\n"
source_yaml_url: https://artifacts.apis.io/socialswarm-si/authentication/socialswarm-si-authentication.yml
summary_line: 1 scheme
tags:
- Artificial Intelligence
- Open Source
- Collaboration
- Research
- Community
---
