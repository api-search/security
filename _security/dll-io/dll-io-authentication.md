---
anonymous_access: true
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: DLL Systems Authentication
name_suffix: Authentication
oauth_flows: []
overview: DLL Systems declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: DLL Systems
provider_slug: dll-io
scheme_count: 2
schemes:
- applies_to:
  - preflightTransaction
  - verifyTransaction
  - MCP preflight_transaction
  - MCP verify_transaction
  description: 'Preflight and Verification are free and unauthenticated. Docs: "No API key, SIWX proof, wallet connection or payment is required."'
  evidence: https://github.com/dllio/dll-execution-docs/blob/main/VERIFICATION.md
  name: none
  type: none
- applies_to:
  - benchmarkTransactions
  description: Benchmark (POST /v1/benchmark/transactions) uses a Sign-In-With-X (SIWX) wallet identity proof followed by an x402 v2 payment challenge. HTTP 402 carries an encoded challenge in the PAYMENT-REQUIRED header and the stage in X-DLL-Benchmark-Stage (identity | payment); the client resubmits with PAYMENT-SIGNATURE (UptoEvmScheme / Permit2) and the SIWX proof.
  evidence: https://github.com/dllio/dll-execution-docs/blob/main/BENCHMARK.md
  headers:
  - PAYMENT-REQUIRED
  - PAYMENT-SIGNATURE
  - X-DLL-Benchmark-Stage
  - Idempotency-Key
  name: siwx-x402
  type: x402
slug: dll-io-authentication
source_filename: dll-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://github.com/dllio/dll-execution-docs/blob/main/VERIFICATION.md\ndocs: https://github.com/dllio/dll-execution-docs/blob/main/QUICKSTART.md\nname: DLL Execution authentication\nschemes:\n- name: none\n  type: none\n  applies_to: [preflightTransaction, verifyTransaction, MCP preflight_transaction, MCP verify_transaction]\n  description: \"Preflight and Verification are free and unauthenticated. Docs: \\\"No API key, SIWX proof, wallet connection or payment is required.\\\"\"\n  evidence: https://github.com/dllio/dll-execution-docs/blob/main/VERIFICATION.md\n- name: siwx-x402\n  type: x402\n  applies_to: [benchmarkTransactions]\n  description: Benchmark (POST /v1/benchmark/transactions) uses a Sign-In-With-X (SIWX) wallet identity proof followed by an x402 v2 payment challenge. HTTP 402 carries an encoded challenge in the PAYMENT-REQUIRED header and the stage in X-DLL-Benchmark-Stage (identity | payment); the client resubmits\
  \ with PAYMENT-SIGNATURE (UptoEvmScheme / Permit2) and the SIWX proof.\n  headers: [PAYMENT-REQUIRED, PAYMENT-SIGNATURE, X-DLL-Benchmark-Stage, Idempotency-Key]\n  evidence: https://github.com/dllio/dll-execution-docs/blob/main/BENCHMARK.md\nnote: No OpenAPI is held in this repo; execution.dll.io (where the docs place the canonical openapi.json) did not answer from here on 2026-12-24 (curl status 000). No OAuth is documented, so no scopes artifact.\n"
source_yaml_url: https://artifacts.apis.io/dll-io/authentication/dll-io-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Artificial Intelligence
- AI Agents
- Blockchain
- Base
- Transaction Simulation
- MCP
- Decision Support
---
