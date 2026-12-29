---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QuantumScan Sign Authentication
name_suffix: Authentication
oauth_flows: []
overview: QuantumScan Sign declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QuantumScan Sign
provider_slug: quantumscan-io
scheme_count: 2
schemes:
- description: 'Public and unauthenticated: "Free, no account." llms.txt says "Verification is free and needs no account."'
  evidence:
  - https://quantumscan.io/en/desarrolladores
  - https://quantumscan.io/llms.txt
  surface: public verification REST API (GET /api/v1/verify, GET /api/log, GET /api/log/anchor/{seq}) and the MCP endpoint https://quantumscan.io/api/mcp
  type: none
- description: The signing API exists only as a plan feature. Its authentication method is not published.
  evidence:
  - https://quantumscan.io/en
  surface: signing API (sold in the "Integration" plan as "API and GitHub Action")
  type: undocumented
slug: quantumscan-io-authentication
source_filename: quantumscan-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://quantumscan.io/en/desarrolladores\ndocs: https://quantumscan.io/en/desarrolladores\nschemes:\n- type: none\n  surface: public verification REST API (GET /api/v1/verify, GET /api/log, GET /api/log/anchor/{seq}) and the MCP endpoint https://quantumscan.io/api/mcp\n  description: 'Public and unauthenticated: \"Free, no account.\" llms.txt says \"Verification is free and needs no account.\"'\n  evidence:\n  - https://quantumscan.io/en/desarrolladores\n  - https://quantumscan.io/llms.txt\n- type: undocumented\n  surface: signing API (sold in the \"Integration\" plan as \"API and GitHub Action\")\n  description: The signing API exists only as a plan feature. Its authentication method is not published.\n  evidence:\n  - https://quantumscan.io/en\n"
source_yaml_url: https://artifacts.apis.io/quantumscan-io/authentication/quantumscan-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Digital Signatures
- Post-Quantum Cryptography
- Document Verification
- Anti-Fraud
- MCP
- Supply Chain
---
