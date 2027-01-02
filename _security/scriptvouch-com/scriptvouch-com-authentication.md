---
anonymous_access: true
api_key_in: []
api_specs:
- filename: scriptvouch-com-badge-api-openapi.yml
  format: yaml
  label: ScriptVouch Badge API
  slug: scriptvouch-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptvouch-com/openapi/scriptvouch-com-badge-api-openapi.yml
- filename: scriptvouch-com-check-api-openapi.yml
  format: yaml
  label: ScriptVouch Check API
  slug: scriptvouch-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptvouch-com/openapi/scriptvouch-com-check-api-openapi.yml
- filename: scriptvouch-com-diff-api-openapi.yml
  format: yaml
  label: ScriptVouch Diff API
  slug: scriptvouch-com-diff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptvouch-com/openapi/scriptvouch-com-diff-api-openapi.yml
- filename: scriptvouch-com-scan-api-openapi.yml
  format: yaml
  label: ScriptVouch Scan API
  slug: scriptvouch-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptvouch-com/openapi/scriptvouch-com-scan-api-openapi.yml
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: ScriptVouch Authentication
name_suffix: Authentication
oauth_flows: []
overview: ScriptVouch declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: ScriptVouch
provider_slug: scriptvouch-com
scheme_count: 2
schemes:
- description: The OpenAPI declares no securitySchemes and no security requirement on its 4 operations. llms.txt describes "keyless GET https://scriptvouch.com/api/check?url=<url>" and the CI templates page states "Zero API keys required for single-target checks."
  operations:
  - scanPaymentPage
  - checkPaymentPage
  - diffScriptInventory
  - getComplianceBadge
  type: none
- description: llms.txt lists browser CSP report ingestion at "POST https://scriptvouch.com/api/csp-report/:siteKey" — a per-site key carried in the path. This endpoint is not in the OpenAPI and how the siteKey is issued is not documented on the pages read.
  type: path-key
slug: scriptvouch-com-authentication
source_filename: scriptvouch-com-authentication.yml
source_heading: Authentication Profile
source_url: https://scriptvouch.com/llms.txt
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://scriptvouch.com/llms.txt\nsources:\n- https://scriptvouch.com/llms.txt\n- https://scriptvouch.com/openapi.json\n- https://scriptvouch.com/ci-templates\nschemes:\n- type: none\n  description: The OpenAPI declares no securitySchemes and no security requirement on its 4 operations. llms.txt describes \"keyless GET https://scriptvouch.com/api/check?url=<url>\"\n    and the CI templates page states \"Zero API keys required for single-target checks.\"\n  operations: [scanPaymentPage, checkPaymentPage, diffScriptInventory, getComplianceBadge]\n- type: path-key\n  description: 'llms.txt lists browser CSP report ingestion at \"POST https://scriptvouch.com/api/csp-report/:siteKey\" — a per-site key carried in the path. This endpoint is not in the OpenAPI and how the siteKey is issued is not documented on the pages read.'\nnote: Paid-plan features (hosted monitoring, evidence packs) are account features billed via Polar.sh; no\
  \ API credential scheme for them is documented.\ndocs: https://scriptvouch.com/llms.txt\n"
source_yaml_url: https://artifacts.apis.io/scriptvouch-com/authentication/scriptvouch-com-authentication.yml
summary_line: 2 schemes
tags:
- Company
- PCI DSS
- Script Integrity
- Subresource Integrity
- Content Security Policy
- Security
- Compliance
- Payments
---
