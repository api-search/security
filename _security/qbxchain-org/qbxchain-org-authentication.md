---
anonymous_access: true
api_key_in: []
api_specs:
- filename: qbxchain-org-chain-json-api-openapi.yml
  format: yaml
  label: QBX Chain Chain.json API
  slug: qbxchain-org-chain-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qbxchain-org/openapi/qbxchain-org-chain-json-api-openapi.yml
- filename: qbxchain-org-core-api-openapi.yml
  format: yaml
  label: QBX Chain Core API
  slug: qbxchain-org-core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qbxchain-org/openapi/qbxchain-org-core-api-openapi.yml
- filename: qbxchain-org-history-json-api-openapi.yml
  format: yaml
  label: QBX Chain History.json API
  slug: qbxchain-org-history-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qbxchain-org/openapi/qbxchain-org-history-json-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: QBX Chain Authentication
name_suffix: Authentication
oauth_flows: []
overview: QBX Chain declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: QBX Chain
provider_slug: qbxchain-org
scheme_count: 2
schemes:
- description: No API key, token or account is needed for GET /chain.json, GET /history.json or POST /api/core.
  evidence: No API key for public reads.
  name: keyless public reads
  type: none
- description: 'POST /api/core needs an Origin header set to one of the listed server origins (https://wallet.qbxchain.org, https://mine.qbxchain.org, https://docs.qbxchain.org, https://qbxchain.org, https://qbx.network) and the header X-QBX: 7. The docs say "Server clients must set Origin to the exact HTTPS host."'
  evidence: Send compact ASCII JSON from the same origin. Server clients must set Origin to the exact HTTPS host.
  name: same-origin request headers (not a credential)
  operations:
  - query
  type: origin-header
slug: qbxchain-org-authentication
source_filename: qbxchain-org-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://docs.qbxchain.org/api\ndocs: https://docs.qbxchain.org/api\nnote: The OpenAPI declares no securitySchemes and no security requirement. The docs say \"Read the Core 0.7 testnet without an account.\" and \"No API key for public reads.\" POST /api/core is gated by origin rather than by a credential. The docs and the bundled toolkit say only the operator can broadcast payments or submit blocks, and no public write credential is documented.\nschemes:\n- type: none\n  name: keyless public reads\n  description: No API key, token or account is needed for GET /chain.json, GET /history.json or POST /api/core.\n  evidence: No API key for public reads.\n- type: origin-header\n  name: same-origin request headers (not a credential)\n  description: 'POST /api/core needs an Origin header set to one of the listed server origins (https://wallet.qbxchain.org, https://mine.qbxchain.org, https://docs.qbxchain.org, https://qbxchain.org,\
  \ https://qbx.network) and the header X-QBX: 7. The docs say \"Server clients must set Origin to the exact HTTPS host.\"'\n  operations: [query]\n  evidence: Send compact ASCII JSON from the same origin. Server clients must set Origin to the exact HTTPS host.\n"
source_yaml_url: https://artifacts.apis.io/qbxchain-org/authentication/qbxchain-org-authentication.yml
summary_line: 2 schemes
tags:
- Company
- Blockchain
- Testnet
- Post-Quantum Cryptography
- Block Explorer
- Read-Only API
---
