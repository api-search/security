---
anonymous_access: false
api_key_in: []
api_specs:
- filename: nexart-io-core-openapi-generated.yml
  format: yaml
  label: NexArt Attestation Node API
  slug: nexart-attestation-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexart-io/openapi/_ae-authored/nexart-io-core-openapi-generated.yml
- filename: nexart-io-evidence-bridge-openapi-generated.yml
  format: yaml
  label: NexArt Evidence Bridge API
  slug: nexart-evidence-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nexart-io/openapi/_ae-authored/nexart-io-evidence-bridge-openapi-generated.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 3
method: searched
name: NexArt Authentication
name_suffix: Authentication
oauth_flows: []
overview: NexArt declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: NexArt
provider_slug: nexart-io
scheme_count: 3
schemes:
- applies_to:
  - https://node.nexart.io (authenticated endpoints)
  - https://bridge.nexart.io (machine ingestion; tenant-scoped, server-side only)
  - https://mcp.nexart.io/ (hosted MCP; no OAuth)
  docs: https://docs.nexart.io/docs/mcp/dashboard-setup
  header: 'Authorization: Bearer <NEXART_API_KEY>'
  issued_by: NexArt dashboard; quota is account-level, keys separate environments and rotation
  key_prefix: nx_live_
  name: NexArt API key
  scheme: bearer
  type: http
- applies_to:
  - /v1/admin/* on the Node
  header: X-Admin-Secret
  in: header
  name: Admin secret
  note: Operator remediation only; not part of normal integration.
  type: apiKey
- description: Short-lived (approximately 90 seconds) single-use ES256 handoff token from the NexArt dashboard, issuer https://nexart.io, audience bridge.nexart.io, delivered in the URL fragment; Bridge then creates its own HttpOnly Secure session cookie. For humans, not machines.
  docs: https://docs.nexart.io/docs/evidence-bridge/authentication
  name: Evidence Bridge dashboard handoff
  type: other
slug: nexart-io-authentication
source_filename: nexart-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "name: NexArt authentication\ngenerated: '2026-12-25'\nmethod: searched\nsource:\n- https://docs.nexart.io/docs/builder-integration-guide\n- https://docs.nexart.io/docs/evidence-bridge/authentication\n- https://docs.nexart.io/docs/mcp/connect\n- https://docs.nexart.io/docs/mcp/dashboard-setup\n- https://docs.nexart.io/docs/security/key-management\ndocs: https://docs.nexart.io/docs/evidence-bridge/authentication\nschemes:\n- name: NexArt API key\n  type: http\n  scheme: bearer\n  header: 'Authorization: Bearer <NEXART_API_KEY>'\n  key_prefix: nx_live_\n  applies_to:\n  - https://node.nexart.io (authenticated endpoints)\n  - https://bridge.nexart.io (machine ingestion; tenant-scoped, server-side only)\n  - https://mcp.nexart.io/ (hosted MCP; no OAuth)\n  issued_by: NexArt dashboard; quota is account-level, keys separate environments and rotation\n  docs: https://docs.nexart.io/docs/mcp/dashboard-setup\n- name: Admin secret\n  type: apiKey\n  in: header\n  header: X-Admin-Secret\n\
  \  applies_to:\n  - /v1/admin/* on the Node\n  note: Operator remediation only; not part of normal integration.\n- name: Evidence Bridge dashboard handoff\n  type: other\n  description: Short-lived (approximately 90 seconds) single-use ES256 handoff token from the NexArt dashboard, issuer https://nexart.io, audience bridge.nexart.io, delivered in the URL fragment; Bridge then creates its own HttpOnly Secure session cookie. For humans, not machines.\n  docs: https://docs.nexart.io/docs/evidence-bridge/authentication\npublic_endpoints:\n- POST /v1/cer/verify\n- GET /v1/cer/public\n- GET /api/public-cer-proof\n- POST /v1/project-bundle/verify\n- GET /health\n- GET /version\n- GET /.well-known/nexart-node.json\noauth: false\n"
source_yaml_url: https://artifacts.apis.io/nexart-io/authentication/nexart-io-authentication.yml
summary_line: 3 schemes
tags:
- Company
- Artificial Intelligence
- AI Governance
- Verification
- Attestation
- Audit Trail
- Cryptography
- MCP
- Compliance
- Agents
---
