---
anonymous_access: false
api_key_in: []
api_specs:
- filename: arcaeon-io-arcaeon-serve-api-openapi.yml
  format: yaml
  label: Arcaeon Arcaeon Serve API
  slug: arcaeon-io-arcaeon-serve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-arcaeon-serve-api-openapi.yml
- filename: arcaeon-io-audit-api-openapi.yml
  format: yaml
  label: Arcaeon Audit API
  slug: arcaeon-io-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-audit-api-openapi.yml
- filename: arcaeon-io-evidence-pack-api-openapi.yml
  format: yaml
  label: Arcaeon Evidence Pack API
  slug: arcaeon-io-evidence-pack-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-evidence-pack-api-openapi.yml
- filename: arcaeon-io-export-api-openapi.yml
  format: yaml
  label: Arcaeon Export API
  slug: arcaeon-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-export-api-openapi.yml
- filename: arcaeon-io-handshake-api-openapi.yml
  format: yaml
  label: Arcaeon Handshake API
  slug: arcaeon-io-handshake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-handshake-api-openapi.yml
- filename: arcaeon-io-health-api-openapi.yml
  format: yaml
  label: Arcaeon Health API
  slug: arcaeon-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-health-api-openapi.yml
- filename: arcaeon-io-log-api-openapi.yml
  format: yaml
  label: Arcaeon Log API
  slug: arcaeon-io-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-log-api-openapi.yml
- filename: arcaeon-io-mandate-api-openapi.yml
  format: yaml
  label: Arcaeon Mandate API
  slug: arcaeon-io-mandate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-mandate-api-openapi.yml
- filename: arcaeon-io-openapi-json-api-openapi.yml
  format: yaml
  label: Arcaeon Openapi.json API
  slug: arcaeon-io-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-openapi-json-api-openapi.yml
- filename: arcaeon-io-pin-api-openapi.yml
  format: yaml
  label: Arcaeon Pin API
  slug: arcaeon-io-pin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-pin-api-openapi.yml
- filename: arcaeon-io-readings-api-openapi.yml
  format: yaml
  label: Arcaeon Readings API
  slug: arcaeon-io-readings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-readings-api-openapi.yml
- filename: arcaeon-io-receipt-api-openapi.yml
  format: yaml
  label: Arcaeon Receipt API
  slug: arcaeon-io-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-receipt-api-openapi.yml
- filename: arcaeon-io-reconcile-api-openapi.yml
  format: yaml
  label: Arcaeon Reconcile API
  slug: arcaeon-io-reconcile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-reconcile-api-openapi.yml
- filename: arcaeon-io-seal-api-openapi.yml
  format: yaml
  label: Arcaeon Seal API
  slug: arcaeon-io-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-seal-api-openapi.yml
- filename: arcaeon-io-second-read-api-openapi.yml
  format: yaml
  label: Arcaeon Second Read API
  slug: arcaeon-io-second-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-second-read-api-openapi.yml
- filename: arcaeon-io-status-api-openapi.yml
  format: yaml
  label: Arcaeon Status API
  slug: arcaeon-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-status-api-openapi.yml
- filename: arcaeon-io-verify-api-openapi.yml
  format: yaml
  label: Arcaeon Verify API
  slug: arcaeon-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arcaeon-io/openapi/arcaeon-io-verify-api-openapi.yml
auth_types:
- http
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Arcaeon Authentication
name_suffix: Authentication
oauth_flows: []
overview: Arcaeon secures its APIs with http across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Arcaeon
provider_slug: arcaeon-io
scheme_count: 2
schemes:
- description: the token in ~/.arcaeon/serve.token (`arcaeon serve --print-token`); X-Arcaeon-Token also works
  name: bearer
  scheme: bearer
  sources:
  - openapi/arcaeon-io-openapi.yml
  type: http
- applies_to: https://witness.arcaeon.io (POST /api/pin, POST /api/renew, credits/balance); GET /api/health, /api/latest and /api/verify need no key
  description: 'Auth honesty (Stage-0): every write here — pin and renewal — is authorized by a bearer key and nothing else. Responses carry auth_level:"bearer-stage0". A key pins only under its own namespace prefix; a deadline write also requires the key bound as that namespace''s deadline owner in owners/<namespace>.json.'
  env_var: ARCAEON_KEY
  name: ARCAEON_KEY (hosted witness)
  scheme: bearer
  sources:
  - https://witness.arcaeon.io/status
  - https://raw.githubusercontent.com/Arcaeon-io/arcaeon/HEAD/README.md
  type: http
slug: arcaeon-io-authentication
source_filename: arcaeon-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource:\n- openapi/arcaeon-io-openapi.yml\n- https://witness.arcaeon.io/status\n- https://raw.githubusercontent.com/Arcaeon-io/arcaeon/HEAD/README.md\nsummary:\n  types:\n  - http\nschemes:\n- name: bearer\n  type: http\n  scheme: bearer\n  description: the token in ~/.arcaeon/serve.token (`arcaeon serve --print-token`); X-Arcaeon-Token also works\n  sources:\n  - openapi/arcaeon-io-openapi.yml\n- name: ARCAEON_KEY (hosted witness)\n  type: http\n  scheme: bearer\n  applies_to: https://witness.arcaeon.io (POST /api/pin, POST /api/renew, credits/balance); GET /api/health, /api/latest and /api/verify need no key\n  description: 'Auth honesty (Stage-0): every write here — pin and renewal — is authorized by a bearer key and nothing else. Responses carry auth_level:\"bearer-stage0\". A key pins only under its own namespace prefix; a deadline write also requires the key bound as that namespace''s deadline owner in owners/<namespace>.json.'\n\
  \  env_var: ARCAEON_KEY\n  sources:\n  - https://witness.arcaeon.io/status\n  - https://raw.githubusercontent.com/Arcaeon-io/arcaeon/HEAD/README.md\ndocs: https://arcaeon.io/witness-practices\n"
source_yaml_url: https://artifacts.apis.io/arcaeon-io/authentication/arcaeon-io-authentication.yml
summary_line: http · 2 schemes
tags:
- Company
- AI Agents
- Audit Logging
- Tamper Evidence
- MCP
- Verification
- Timestamping
- Developer Tools
---
