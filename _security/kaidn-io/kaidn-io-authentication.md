---
anonymous_access: false
api_key_in:
- header
api_specs:
- filename: kaidn-io-bulk-api-openapi.yml
  format: yaml
  label: Kaidn Bulk API
  slug: kaidn-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-bulk-api-openapi.yml
- filename: kaidn-io-checks-api-openapi.yml
  format: yaml
  label: Kaidn Checks API
  slug: kaidn-io-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-checks-api-openapi.yml
- filename: kaidn-io-config-api-openapi.yml
  format: yaml
  label: Kaidn Config API
  slug: kaidn-io-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-config-api-openapi.yml
- filename: kaidn-io-events-api-openapi.yml
  format: yaml
  label: Kaidn Events API
  slug: kaidn-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-events-api-openapi.yml
- filename: kaidn-io-lists-api-openapi.yml
  format: yaml
  label: Kaidn Lists API
  slug: kaidn-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-lists-api-openapi.yml
- filename: kaidn-io-privacy-api-openapi.yml
  format: yaml
  label: Kaidn Privacy API
  slug: kaidn-io-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-privacy-api-openapi.yml
- filename: kaidn-io-scoring-api-openapi.yml
  format: yaml
  label: Kaidn Scoring API
  slug: kaidn-io-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-scoring-api-openapi.yml
- filename: kaidn-io-service-api-openapi.yml
  format: yaml
  label: Kaidn Service API
  slug: kaidn-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaidn-io/openapi/kaidn-io-service-api-openapi.yml
auth_types:
- apiKey
description: ''
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: Kaidn Authentication
name_suffix: Authentication
oauth_flows: []
overview: Kaidn secures its APIs with apiKey across 2 declared security schemes, as derived from its OpenAPI definitions.
provider_name: Kaidn
provider_slug: kaidn-io
scheme_count: 2
schemes:
- description: Your tenant API key. A `Bearer` token in `Authorization` is also accepted.
  in: header
  key_prefix: kdn_live_
  name: apiKey
  parameter: x-api-key
  sources:
  - openapi/kaidn-io-openapi.yml
  - https://kaidn.io/docs/keys
  type: apiKey
- description: Publishable tracker key used only by the browser fingerprint tracker (https://api.kaidn.io/fp/pk_live_YOUR_KEY.js). "It is locked to the domains you set on the tracker, so a copied key cannot be used from another site, and it can only ever send fingerprints." Not part of the OpenAPI /v1 surface.
  in: path
  key_prefix: pk_live_
  name: publishableTrackerKey
  sources:
  - https://kaidn.io/docs/keys
  - https://kaidn.io/docs/api
  type: apiKey
slug: kaidn-io-authentication
source_filename: kaidn-io-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: searched\nsource: https://kaidn.io/docs/keys\ndocs: https://kaidn.io/docs/keys\nsummary:\n  types:\n  - apiKey\n  api_key_in:\n  - header\nschemes:\n- name: apiKey\n  type: apiKey\n  in: header\n  parameter: x-api-key\n  description: Your tenant API key. A `Bearer` token in `Authorization` is also accepted.\n  key_prefix: kdn_live_\n  sources:\n  - openapi/kaidn-io-openapi.yml\n  - https://kaidn.io/docs/keys\n- name: publishableTrackerKey\n  type: apiKey\n  in: path\n  key_prefix: pk_live_\n  description: 'Publishable tracker key used only by the browser fingerprint tracker (https://api.kaidn.io/fp/pk_live_YOUR_KEY.js). \"It is locked to the domains you set on the tracker, so a copied key cannot be used from another site, and it can only ever send fingerprints.\" Not part of the OpenAPI /v1 surface.'\n  sources:\n  - https://kaidn.io/docs/keys\n  - https://kaidn.io/docs/api\nkey_management:\n  issuance: Keys are created in the dashboard API\
  \ keys page (https://kaidn.io/app/apis); one per integration or environment.\n  shown_once: true\n  stored: hash only\n  revocation: '\"A revoked key is rejected on its very next request, no propagation delay.\"'\n  scope: '\"Keys reach the scoring & data endpoints only; account and key management stay session-only in the dashboard.\"'\noauth: none documented\n"
source_yaml_url: https://artifacts.apis.io/kaidn-io/authentication/kaidn-io-authentication.yml
summary_line: apiKey · 2 schemes
tags:
- Company
- Fraud Detection
- Fraud Prevention
- Risk Scoring
- Device Fingerprinting
- IP Intelligence
- Email Verification
- Account Takeover
- Security
- MCP
---
