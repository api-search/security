---
anonymous_access: false
api_key_in: []
api_specs:
- filename: vestiarion-xyz-counterparties-api-openapi.yml
  format: yaml
  label: Vestiarion Counterparties API
  slug: vestiarion-xyz-counterparties-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-counterparties-api-openapi.yml
- filename: vestiarion-xyz-evidence-api-openapi.yml
  format: yaml
  label: Vestiarion Evidence API
  slug: vestiarion-xyz-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-evidence-api-openapi.yml
- filename: vestiarion-xyz-insights-api-openapi.yml
  format: yaml
  label: Vestiarion Insights API
  slug: vestiarion-xyz-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-insights-api-openapi.yml
- filename: vestiarion-xyz-ledger-api-openapi.yml
  format: yaml
  label: Vestiarion Ledger API
  slug: vestiarion-xyz-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-ledger-api-openapi.yml
- filename: vestiarion-xyz-milestones-api-openapi.yml
  format: yaml
  label: Vestiarion Milestones API
  slug: vestiarion-xyz-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-milestones-api-openapi.yml
- filename: vestiarion-xyz-payables-and-receivables-api-openapi.yml
  format: yaml
  label: Vestiarion Payables and receivables API
  slug: vestiarion-xyz-payables-and-receivables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-payables-and-receivables-api-openapi.yml
- filename: vestiarion-xyz-treasury-api-openapi.yml
  format: yaml
  label: Vestiarion Treasury API
  slug: vestiarion-xyz-treasury-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-treasury-api-openapi.yml
- filename: vestiarion-xyz-workspace-api-openapi.yml
  format: yaml
  label: Vestiarion Workspace API
  slug: vestiarion-xyz-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vestiarion-xyz/openapi/vestiarion-xyz-workspace-api-openapi.yml
auth_types: []
description: Workspace API keys are sent as a bearer token in the Authorization header.
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Vestiarion Authentication
name_suffix: Authentication
oauth_flows: []
overview: Vestiarion declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Vestiarion
provider_slug: vestiarion-xyz
scheme_count: 1
schemes:
- evidence: 'Send the key in the `Authorization` header, as a bearer token:'
  header: Authorization
  how_to_obtain: An owner or admin creates a key in the workspace Settings page under API keys; the full key is shown once after creation.
  location: header
  name: Authorization
  type: http-bearer
slug: vestiarion-xyz-authentication
source_filename: vestiarion-xyz-authentication.yml
source_heading: Authentication Profile
source_url: https://www.vestiarion.xyz/docs/get-started/authentication.md
source_yaml: "generated: '2026-11-28'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://www.vestiarion.xyz/docs/get-started/authentication.md\nsources:\n- https://www.vestiarion.xyz/docs/get-started/authentication.md\n- https://www.vestiarion.xyz/docs/get-started/authentication\n- https://www.vestiarion.xyz/docs/get-started/quickstart\n- https://www.vestiarion.xyz/docs/get-started/quickstart.md\ndescription: Workspace API keys are sent as a bearer token in the Authorization header.\nschemes:\n- type: http-bearer\n  name: Authorization\n  evidence: 'Send the key in the `Authorization` header, as a bearer token:'\n  location: header\n  header: Authorization\n  how_to_obtain: An owner or admin creates a key in the workspace Settings page under API keys; the full key is shown once after creation.\ndocs: https://www.vestiarion.xyz/docs/get-started/authentication.md\n"
source_yaml_url: https://artifacts.apis.io/vestiarion-xyz/authentication/vestiarion-xyz-authentication.yml
summary_line: 1 scheme
tags:
- Payments
- AI Agents
- USDC
- Small Business
- Crypto Payments
---
