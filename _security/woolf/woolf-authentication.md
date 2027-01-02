---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Woolf Authentication
name_suffix: Authentication
oauth_flows: []
overview: Woolf declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Woolf
provider_slug: woolf
scheme_count: 2
schemes:
- applies_to: GraphQL API https://api.woolf.university/v1
  header: Authorization
  in: header
  name: College Token
  obtain: Retrieve your college token from the Configurations tab in College Settings on AMS.
  scheme: bearer
  type: http
- applies_to: Woolf SDK (sdk.woolf.university) user context
  bearerFormat: JWT
  name: User Token
  obtain: Sign a JWT with the College Secret containing collegeId and the user id, or call the generateUserToken mutation.
  scheme: bearer
  type: http
slug: woolf-authentication
source_filename: woolf-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://woolf.education/help/woolf-api-overview\n- https://woolf.education/help/getting-started-for-developers\n- https://woolf.education/help/generate-user-token\ndocs: https://woolf.education/help/getting-started-for-developers\nsummary: Server-side GraphQL calls use a per-college API token sent as a Bearer token; browser SDK sessions use a per-user JWT signed with the College Secret. v1 removed v0's per-student OAuth tokens (authorizeOAuth, refresh).\nschemes:\n- name: College Token\n  type: http\n  scheme: bearer\n  in: header\n  header: Authorization\n  applies_to: GraphQL API https://api.woolf.university/v1\n  obtain: Retrieve your college token from the Configurations tab in College Settings on AMS.\n- name: User Token\n  type: http\n  scheme: bearer\n  bearerFormat: JWT\n  applies_to: Woolf SDK (sdk.woolf.university) user context\n  obtain: Sign a JWT with the College Secret containing collegeId and the user id,\
  \ or call the generateUserToken mutation.\n"
source_yaml_url: https://artifacts.apis.io/woolf/authentication/woolf-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Education
- Higher Education
- Accreditation
- EdTech
- GraphQL
- LMS
- Webhook
---
