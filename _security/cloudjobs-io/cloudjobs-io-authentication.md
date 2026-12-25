---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 0
method: searched
name: CloudJobs Authentication
name_suffix: Authentication
oauth_flows: []
overview: CloudJobs declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: CloudJobs
provider_slug: cloudjobs-io
scheme_count: 2
schemes:
- applies_to: https://cloudjobs.io/mcp
  description: Public, read-only, stateless streamable-HTTP MCP endpoint; no API key, token or OAuth flow is documented.
  evidence: No auth All data is public; no API key needed
  name: none
  type: none
- applies_to: https://cloudjobs.io/datasets
  description: Static CSV/JSON dataset downloads (CC BY 4.0), served from cloudjobs.io and GitHub release assets without credentials.
  name: none
  type: none
slug: cloudjobs-io-authentication
source_filename: cloudjobs-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://cloudjobs.io/mcp\ndocs: https://cloudjobs.io/mcp\nsummary: The public MCP server and the open datasets require no authentication. The MCP page states \"No auth — All data is public; no API key needed\" and instructs ChatGPT users to \"Choose No authentication\". No OpenAPI contract is published.\nschemes:\n- name: none\n  type: none\n  applies_to: https://cloudjobs.io/mcp\n  description: Public, read-only, stateless streamable-HTTP MCP endpoint; no API key, token or OAuth flow is documented.\n  evidence: \"No auth All data is public; no API key needed\"\n- name: none\n  type: none\n  applies_to: https://cloudjobs.io/datasets\n  description: Static CSV/JSON dataset downloads (CC BY 4.0), served from cloudjobs.io and GitHub release assets without credentials.\n"
source_yaml_url: https://artifacts.apis.io/cloudjobs-io/authentication/cloudjobs-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Jobs
- Careers
- Cloud Computing
- DevOps
- Certifications
- Salary Data
- Open Data
- MCP
---
