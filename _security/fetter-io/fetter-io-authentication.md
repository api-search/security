---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Fetter Authentication
name_suffix: Authentication
oauth_flows: []
overview: Fetter declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: Fetter
provider_slug: fetter-io
scheme_count: 2
schemes:
- applies_to: https://mcp.fetter.io/mcp
  evidence: initialize and tools/list returned 200 without credentials
  name: mcp-anonymous
  type: none
- applies_to: Fetter Orb web console
  evidence: https://fetter.io/docs - "Fetter Orb uses GitHub for identity management"
  name: github-sign-in
  provider: GitHub
  type: oauth2
slug: fetter-io-authentication
source_filename: fetter-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://fetter.io/mcp ; https://fetter.io/docs ; live MCP probe\nsummary: The remote MCP server is anonymous (no credentials). Fetter Orb (the web console) uses GitHub sign-in; no API key or OAuth scheme for a public API is documented.\ndocs: https://fetter.io/docs\nschemes:\n- name: mcp-anonymous\n  type: none\n  applies_to: https://mcp.fetter.io/mcp\n  evidence: initialize and tools/list returned 200 without credentials\n- name: github-sign-in\n  type: oauth2\n  provider: GitHub\n  applies_to: Fetter Orb web console\n  evidence: https://fetter.io/docs - \"Fetter Orb uses GitHub for identity management\"\n"
source_yaml_url: https://artifacts.apis.io/fetter-io/authentication/fetter-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Software Supply Chain
- Vulnerability Scanning
- MCP
- Open Source
- Security
- Dependency Management
- SBOM
---
