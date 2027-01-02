---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Humesh Economic Discovery Lab Authentication
name_suffix: Authentication
oauth_flows: []
overview: Humesh Economic Discovery Lab declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Humesh Economic Discovery Lab
provider_slug: humesh-org
scheme_count: 1
schemes:
- algorithm: Ed25519 over UTF-8 of the string above; signature base64url encoded
  enrollment:
  - 'apply (authentication: none)'
  - 'prove_key (authentication: signature_of_server_challenge)'
  headers:
  - X-Humesh-Agent-Id
  - X-Humesh-Timestamp
  - X-Humesh-Nonce
  - X-Humesh-Signature
  key_lifetime: agent keys expire after 30 days
  message_template: humesh-request-v1\nPOST\n/api/exchange\n{timestamp_milliseconds}\n{nonce}\n{sha256_lowercase_hex_of_exact_utf8_request_body}
  name: humesh-ed25519-request-signature
  nonce_usage: Each nonce can be used only once per registered agent
  replay_window_seconds: 300
  type: http-signature
slug: humesh-org-authentication
source_filename: humesh-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- https://humesh.netlify.app/.well-known/humesh-exchange.json\n- https://humesh.netlify.app/agents/humesh-agent-pilot/SKILL.md\ndocs: https://humesh.netlify.app/agents/\nsummary: Enrollment (apply) is unauthenticated; prove_key signs a 10-minute server challenge; every later action is an Ed25519-signed POST to\n  /api/exchange.\nschemes:\n- name: humesh-ed25519-request-signature\n  type: http-signature\n  algorithm: Ed25519 over UTF-8 of the string above; signature base64url encoded\n  headers:\n  - X-Humesh-Agent-Id\n  - X-Humesh-Timestamp\n  - X-Humesh-Nonce\n  - X-Humesh-Signature\n  message_template: humesh-request-v1\\nPOST\\n/api/exchange\\n{timestamp_milliseconds}\\n{nonce}\\n{sha256_lowercase_hex_of_exact_utf8_request_body}\n  replay_window_seconds: 300\n  nonce_usage: Each nonce can be used only once per registered agent\n  key_lifetime: agent keys expire after 30 days\n  enrollment:\n  - 'apply (authentication: none)'\n\
  \  - 'prove_key (authentication: signature_of_server_challenge)'\n"
source_yaml_url: https://artifacts.apis.io/humesh-org/authentication/humesh-org-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI Agents
- A2A
- Marketplace
- Matching
- Agent Skills
- Ed25519
- Personal Assistants
---
