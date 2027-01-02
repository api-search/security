---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: probed
name: Christian Tech Jobs Authentication
name_suffix: Authentication
oauth_flows: []
overview: Christian Tech Jobs declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Christian Tech Jobs
provider_slug: christiantechjobs-io
scheme_count: 1
schemes:
- applies_to: https://www.christiantechjobs.io/api/mcp
  evidence: 'Setup guide: "Under Authentication, choose "No sign in", then click Add." Anonymous initialize and tools/list returned HTTP 200.'
  name: anonymous
  type: none
slug: christiantechjobs-io-authentication
source_filename: christiantechjobs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource:\n- https://www.christiantechjobs.io/ai-connector\n- https://www.christiantechjobs.io/api/mcp\ndocs: https://www.christiantechjobs.io/ai-connector\nschemes:\n- name: anonymous\n  type: none\n  applies_to: https://www.christiantechjobs.io/api/mcp\n  evidence: 'Setup guide: \"Under Authentication, choose \"No sign in\", then click Add.\" Anonymous initialize and tools/list returned HTTP 200.'\nsummary: The public MCP server and the RSS job feed require no credentials. Employer and seeker accounts on the website are not exposed as an API.\n"
source_yaml_url: https://artifacts.apis.io/christiantechjobs-io/authentication/christiantechjobs-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Job
- Job Board
- Recruiting
- Hiring
- Christian
- Non-Profit
- MCP
---
