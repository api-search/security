---
anonymous_access: false
api_key_in: []
api_specs:
- filename: lineitemlynx-com-aws-api-openapi.yml
  format: yaml
  label: LineItemLynx Aws API
  slug: lineitemlynx-com-aws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-aws-api-openapi.yml
- filename: lineitemlynx-com-balance-api-openapi.yml
  format: yaml
  label: LineItemLynx Balance API
  slug: lineitemlynx-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-balance-api-openapi.yml
- filename: lineitemlynx-com-checkout-api-openapi.yml
  format: yaml
  label: LineItemLynx Checkout API
  slug: lineitemlynx-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-checkout-api-openapi.yml
- filename: lineitemlynx-com-register-api-openapi.yml
  format: yaml
  label: LineItemLynx Register API
  slug: lineitemlynx-com-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-register-api-openapi.yml
- filename: lineitemlynx-com-usage-api-openapi.yml
  format: yaml
  label: LineItemLynx Usage API
  slug: lineitemlynx-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-usage-api-openapi.yml
- filename: lineitemlynx-com-well-known-api-openapi.yml
  format: yaml
  label: LineItemLynx .well Known API
  slug: lineitemlynx-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-well-known-api-openapi.yml
- filename: lineitemlynx-com-health-api-openapi.yml
  format: yaml
  label: LineItemLynx Health API
  slug: lineitemlynx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-health-api-openapi.yml
- filename: lineitemlynx-com-verify-api-openapi.yml
  format: yaml
  label: LineItemLynx Verify API
  slug: lineitemlynx-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lineitemlynx-com/openapi/lineitemlynx-com-verify-api-openapi.yml
auth_types: []
description: The commercial API takes a bearer key that the customer generates locally and then registers for free. The sandbox uses a different, operator-issued key.
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: LineItemLynx Authentication
name_suffix: Authentication
oauth_flows: []
overview: LineItemLynx declares 3 security scheme(s) across its OpenAPI definitions.
provider_name: LineItemLynx
provider_slug: lineitemlynx-com
scheme_count: 3
schemes:
- api: commercial
  evidence: The init command generates a 256-bit bearer secret on your device.
  format: llx_ followed by 64 lowercase hex characters
  header: Authorization
  host: https://commerce.lineitemlynx.com
  how_to_obtain: Run "node customer.mjs init" to generate the key on your device, then "node customer.mjs register" (POST /v1/register). Registration creates a zero-credit account.
  name: customerKey
  scheme: bearer
  type: http
- api: sandbox
  format: 64 lowercase hexadecimal characters
  header: Authorization
  host: https://api.lineitemlynx.com
  how_to_obtain: Operator-issued customer key, server side only.
  name: customerKey
  scheme: bearer
  type: http
- api: aws-marketplace
  headers:
  - Idempotency-Key
  - X-Recovery-Key
  - PAYMENT-SIGNATURE
  - DPoP
  name: PAYMENT-SIGNATURE
  note: Documented only; the published contract describes the endpoint as locked.
  scheme: x402
  type: http
slug: lineitemlynx-com-authentication
source_filename: lineitemlynx-com-authentication.yml
source_heading: Authentication Profile
source_url: https://lineitemlynx.com/commercial-guide.md
source_yaml: "generated: '2026-12-24'\nmethod: searched\nsource: https://lineitemlynx.com/commercial-guide.md\nsources:\n- https://lineitemlynx.com/commercial-guide.md\n- https://lineitemlynx.com/commercial-openapi.json\n- https://lineitemlynx.com/Agent-guide.html\n- https://lineitemlynx.com/AWS-guide.html\ndescription: The commercial API takes a bearer key that the customer generates locally and then registers for free. The sandbox uses a different,\n  operator-issued key.\nschemes:\n- type: http\n  scheme: bearer\n  name: customerKey\n  api: commercial\n  host: https://commerce.lineitemlynx.com\n  header: Authorization\n  format: llx_ followed by 64 lowercase hex characters\n  how_to_obtain: Run \"node customer.mjs init\" to generate the key on your device, then \"node customer.mjs register\" (POST /v1/register). Registration\n    creates a zero-credit account.\n  evidence: The init command generates a 256-bit bearer secret on your device.\n- type: http\n  scheme: bearer\n  name: customerKey\n\
  \  api: sandbox\n  host: https://api.lineitemlynx.com\n  header: Authorization\n  format: 64 lowercase hexadecimal characters\n  how_to_obtain: Operator-issued customer key, server side only.\n- type: http\n  scheme: x402\n  name: PAYMENT-SIGNATURE\n  api: aws-marketplace\n  headers:\n  - Idempotency-Key\n  - X-Recovery-Key\n  - PAYMENT-SIGNATURE\n  - DPoP\n  note: Documented only; the published contract describes the endpoint as locked.\ndocs: https://lineitemlynx.com/commercial-guide.md\n"
source_yaml_url: https://artifacts.apis.io/lineitemlynx-com/authentication/lineitemlynx-com-authentication.yml
summary_line: 3 schemes
tags:
- Purchase Order Verification
- Purchase Orders
- Procurement
- Accounts Payable
- Verification
- AWS Marketplace
---
