---
anonymous_access: false
api_key_in: []
api_specs:
- filename: satgate-io-guides-openapi-generated.yml
  format: yaml
  label: SatGate – Economic Firewall for AI Agents guides API
  slug: guides-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satgate-io/openapi/_ae-authored/satgate-io-guides-openapi-generated.yml
- filename: satgate-io-reference-openapi-generated.yml
  format: yaml
  label: SatGate – Economic Firewall for AI Agents reference API
  slug: reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/satgate-io/openapi/_ae-authored/satgate-io-reference-openapi-generated.yml
auth_types: []
description: Authentication schemes for SatGate agents
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: SatGate – Economic Firewall for AI Agents Authentication
name_suffix: Authentication
oauth_flows: []
overview: SatGate – Economic Firewall for AI Agents declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: SatGate – Economic Firewall for AI Agents
provider_slug: satgate-io
scheme_count: 1
schemes:
- evidence: '# AUTHORIZATION_BEARER_HEADER is the full bearer Authorization header from your token issuer.'
  header: Authorization
  how_to_obtain: Mint a token via the dashboard or Mint identity flow, then provide it as a Bearer token in the Authorization header.
  location: header
  name: Authorization
  type: http-bearer
slug: satgate-io-authentication
source_filename: satgate-io-authentication.yml
source_heading: Authentication Profile
source_url: https://cloud.satgate.io/docs/guides/sdk
source_yaml: "generated: '2026-12-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://cloud.satgate.io/docs/guides/sdk\nsources:\n- https://cloud.satgate.io/docs/guides/sdk\n- https://cloud.satgate.io/docs/guides/delegation\n- https://cloud.satgate.io/docs/guides/mint-identity\n- https://cloud.satgate.io/docs/quickstart/cloud\ndescription: Authentication schemes for SatGate agents\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: '# AUTHORIZATION_BEARER_HEADER is the full bearer Authorization header from your token issuer.'\n  location: header\n  header: Authorization\n  how_to_obtain: Mint a token via the dashboard or Mint identity flow, then provide it as a Bearer token in the Authorization header.\ndocs: https://cloud.satgate.io/docs/guides/sdk\n"
source_yaml_url: https://artifacts.apis.io/satgate-io/authentication/satgate-io-authentication.yml
summary_line: 1 scheme
tags:
- Company
- AI
- Security
- Budgeting
- MCP
- Governance
---
