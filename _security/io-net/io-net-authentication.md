---
anonymous_access: false
api_key_in: []
api_specs:
- filename: io-net-guides-openapi-generated.yml
  format: yaml
  label: io.net guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/io-net/openapi/_ae-authored/io-net-guides-openapi-generated.yml
- filename: io-net-reference-openapi-generated.yml
  format: yaml
  label: io.net reference API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/io-net/openapi/_ae-authored/io-net-reference-openapi-generated.yml
auth_types: []
description: Authentication schemes for io.net APIs
kind: authentication
layout: security
mechanism_count: 4
method: searched
name: io.net Authentication
name_suffix: Authentication
oauth_flows: []
overview: io.net declares 4 security scheme(s) across its OpenAPI definitions.
provider_name: io.net
provider_slug: io-net
scheme_count: 4
schemes:
- evidence: API keys must be included in the Authorization header of all requests to IO Intelligence APIs.
  header: Authorization
  how_to_obtain: Create an API key in the API Keys and Secrets tab; the key is displayed once and must be stored securely.
  location: header
  name: API Key
  type: http-bearer
- evidence: All sub-key management endpoints use your admin API key in the x-api-key header.
  header: x-api-key
  how_to_obtain: Create a sub‑API key via the admin create endpoint using an existing admin API key; the returned key value is shown once.
  location: header
  name: Sub‑API Key (Admin)
  type: apiKey
- evidence: Sub‑keys themselves authenticate inference calls (chat completions and the other inference endpoints) using the same header — they are recognized automatically by the API.
  header: x-api-key
  how_to_obtain: Obtain the sub‑API key value from the admin create response and use it in the x-api-key header for inference calls.
  location: header
  name: Sub‑API Key (Inference)
  type: apiKey
- evidence: The IO Explorer APIs are public. You do not need a token or an API key to call them.
  name: IO Explorer Public API
  type: other
slug: io-net-authentication
source_filename: io-net-authentication.yml
source_heading: Authentication Profile
source_url: https://io.net/docs/guides/intelligence/api-keys-and-secrets
source_yaml: "generated: '2026-12-10'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://io.net/docs/guides/intelligence/api-keys-and-secrets\nsources:\n- https://io.net/docs/guides/intelligence/api-keys-and-secrets\n- https://io.net/docs/guides/intelligence/sub-api-keys\n- https://io.net/docs/reference/io-explorer/getting-started-with-your-api\n- https://io.net/docs/guides/getting-started\ndescription: Authentication schemes for io.net APIs\nschemes:\n- type: http-bearer\n  name: API Key\n  evidence: API keys must be included in the Authorization header of all requests to IO Intelligence APIs.\n  location: header\n  header: Authorization\n  how_to_obtain: Create an API key in the API Keys and Secrets tab; the key is displayed once and must be stored securely.\n- type: apiKey\n  name: Sub‑API Key (Admin)\n  evidence: All sub-key management endpoints use your admin API key in the x-api-key header.\n  location: header\n  header: x-api-key\n  how_to_obtain: Create\
  \ a sub‑API key via the admin create endpoint using an existing admin API key; the returned key value is shown once.\n- type: apiKey\n  name: Sub‑API Key (Inference)\n  evidence: Sub‑keys themselves authenticate inference calls (chat completions and the other inference endpoints) using the same header — they\n    are recognized automatically by the API.\n  location: header\n  header: x-api-key\n  how_to_obtain: Obtain the sub‑API key value from the admin create response and use it in the x-api-key header for inference calls.\n- type: other\n  name: IO Explorer Public API\n  evidence: The IO Explorer APIs are public. You do not need a token or an API key to call them.\ndocs: https://io.net/docs/guides/intelligence/api-keys-and-secrets\n"
source_yaml_url: https://artifacts.apis.io/io-net/authentication/io-net-authentication.yml
summary_line: 4 schemes
tags:
- Artificial Intelligence
- GPU
- Decentralized Compute
- DePIN
- Web3
- Solana
- Inference
- LLM
- Distributed Computing
- Ray
- Kubernetes
- Containers
- Confidential Compute
- Agents
- MCP
---
