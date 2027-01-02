---
anonymous_access: false
api_key_in: []
auth_types: []
description: Clodo uses a simple API key authentication scheme.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Clodo Authentication
name_suffix: Authentication
oauth_flows: []
overview: Clodo declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Clodo
provider_slug: clodo
scheme_count: 1
schemes:
- evidence: Pass the raw key in the `x-api-key` header.
  header: x-api-key
  how_to_obtain: Mint a new key in the API Console → API Keys page; the raw secret is shown once.
  location: header
  name: API Key
  type: apiKey
slug: clodo-authentication
source_filename: clodo-authentication.yml
source_heading: Authentication Profile
source_url: https://docs.clodo.ai/get-api-key.md
source_yaml: "generated: '2026-12-18'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://docs.clodo.ai/get-api-key.md\nsources:\n- https://docs.clodo.ai/get-api-key.md\n- https://docs.clodo.ai/api-reference/authentication.md\n- https://docs.clodo.ai/guides/webhook-secrets.md\n- https://docs.clodo.ai/guides/webhook-signing.md\ndescription: Clodo uses a simple API key authentication scheme.\nschemes:\n- type: apiKey\n  name: API Key\n  evidence: Pass the raw key in the `x-api-key` header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Mint a new key in the API Console → API Keys page; the raw secret is shown once.\ndocs: https://docs.clodo.ai/get-api-key.md\n"
source_yaml_url: https://artifacts.apis.io/clodo/authentication/clodo-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Recruiting
- Artificial Intelligence
- People Search
- Automation
---
