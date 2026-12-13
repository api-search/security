---
anonymous_access: false
api_key_in: []
api_specs:
- filename: zoho-projects-openapi-generated.yml
  format: yaml
  label: Zoho Projects API
  slug: zoho-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-projects/openapi/_ae-authored/zoho-projects-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Zoho Projects Authentication
name_suffix: Authentication
oauth_flows: []
overview: Zoho Projects declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Zoho Projects
provider_slug: zoho-projects
scheme_count: 1
schemes:
- flows:
  - server-based
  - client-based
  - mobile & desktop-based
  - limited input devices
  - self client
  header: 'Authorization: Bearer {access-token-value}'
  name: Zoho Accounts OAuth 2.0
  scopes_ref: scopes/zoho-projects-scopes.yml
  type: oauth2
slug: zoho-projects-authentication
source_filename: zoho-projects-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: Zoho Projects authentication\ngenerated: '2026-11-25'\nmethod: searched\nsource: https://projects.zoho.com/api-docs#oauth-overview\ndocs: https://www.zoho.com/developer/oauth/introduction.html\nschemes:\n- type: oauth2\n  name: Zoho Accounts OAuth 2.0\n  header: 'Authorization: Bearer {access-token-value}'\n  flows:\n  - server-based\n  - client-based\n  - mobile & desktop-based\n  - limited input devices\n  - self client\n  scopes_ref: scopes/zoho-projects-scopes.yml\nmulti_dc: Zoho operates data centers in multiple regions. If your application serves users across regions, you must enable Multi DC support in the API console and use region-specific endpoints for both\n  OAuth and Zoho Projects API calls.\nrelated:\n- https://www.zoho.com/developer/oauth/self-client/overview.html\n- https://www.zoho.com/developer/oauth/multi-dc-support.html\n"
source_yaml_url: https://artifacts.apis.io/zoho-projects/authentication/zoho-projects-authentication.yml
summary_line: 1 scheme
tags:
- Project Management
- Task
- Milestones
- Bug Tracking
- Time Tracking
- Team Collaboration
- Gantt Charts
- Timesheets
- Forums
- Documents
---
