---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Skopik Authentication
name_suffix: Authentication
oauth_flows: []
overview: Skopik declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Skopik
provider_slug: skopik-com
scheme_count: 2
schemes:
- access_levels:
  - full
  - read
  description: Org API key, scoped to a single org with either full (read/write) or read (read-only) access. Keys never manage org members, invites, or transfers. Created in console Settings → Keys.
  header: 'Authorization: Bearer <key>'
  key_example_prefix: mhk_
  key_example_prefix_source: https://platform.skopik.com/docs/mcp.md (example "Bearer mhk_your_org_api_key")
  name: orgApiKey
  scheme: bearer
  type: http
- additional_headers:
  - description: The org id the person token acts on.
    name: x-mh-org
  description: Person access token (via console or 'skopik login --person'); required for managing org members, invites, and resource transfers.
  header: 'Authorization: Bearer <token>'
  name: personAccessToken
  scheme: bearer
  type: http
slug: skopik-com-authentication
source_filename: skopik-com-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: searched\nsource: https://platform.skopik.com/docs/api-reference.md\ndocs: https://platform.skopik.com/docs/api-reference/\nschemes:\n- name: orgApiKey\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <key>'\n  description: Org API key, scoped to a single org with either full (read/write) or read (read-only) access. Keys never manage org members, invites, or transfers. Created in console Settings → Keys.\n  key_example_prefix: mhk_\n  key_example_prefix_source: https://platform.skopik.com/docs/mcp.md (example \"Bearer mhk_your_org_api_key\")\n  access_levels: [full, read]\n- name: personAccessToken\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <token>'\n  additional_headers:\n  - name: x-mh-org\n    description: The org id the person token acts on.\n  description: Person access token (via console or 'skopik login --person'); required for managing org members, invites, and resource transfers.\napplies_to:\n\
  - Control API https://api.platform.skopik.com/v1\n- MCP endpoint https://api.platform.skopik.com/mcp\nfailed_auth: Failed key checks are rate-limited (429 too_many_failed_keys) after 20 failures per minute per client IP.\nroles:\n- Owner (full access including billing, members, and org transfers)\n- Developer (create/deploy/modify resources)\n- Viewer (read-only across all products)\nroles_source: https://platform.skopik.com/docs/orgs-billing.md\noauth: none documented\n"
source_yaml_url: https://artifacts.apis.io/skopik-com/authentication/skopik-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Cloud Platform
- Serverless
- Sandbox
- Database
- MCP
- Developer Tools
---
