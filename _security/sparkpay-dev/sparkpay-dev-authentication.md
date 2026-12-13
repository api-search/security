---
anonymous_access: false
api_key_in: []
auth_types: []
description: Authentication methods as documented
kind: authentication
layout: security
mechanism_count: 2
method: searched
name: SparkPay Authentication
name_suffix: Authentication
oauth_flows: []
overview: SparkPay declares 2 security scheme(s) across its OpenAPI definitions.
provider_name: SparkPay
provider_slug: sparkpay-dev
scheme_count: 2
schemes:
- evidence: 'Admin key App registration Authorization: Bearer ${AUTH_SECRET}'
  header: Authorization
  location: header
  name: Admin key
  type: http-bearer
- evidence: Dev Dashboard API Google OAuth session cookie
  location: cookie
  name: NextAuth session
  type: other
slug: sparkpay-dev-authentication
source_filename: sparkpay-dev-authentication.yml
source_heading: Authentication Profile
source_url: https://sparkpay.dev/docs/api
source_yaml: "generated: '2026-11-25'\nmethod: searched\ngenerator: extract-docs-artifacts.py (local)\nsource: https://sparkpay.dev/docs/api\nsources:\n- https://sparkpay.dev/docs/api\n- https://sparkpay.dev/docs/integration\ndescription: Authentication methods as documented\nschemes:\n- type: http-bearer\n  name: Admin key\n  evidence: 'Admin key App registration Authorization: Bearer ${AUTH_SECRET}'\n  location: header\n  header: Authorization\n- type: other\n  name: NextAuth session\n  evidence: Dev Dashboard API Google OAuth session cookie\n  location: cookie\nnote: No OAuth2 flows are described for client authentication.\ndocs: https://sparkpay.dev/docs/api\n"
source_yaml_url: https://artifacts.apis.io/sparkpay-dev/authentication/sparkpay-dev-authentication.yml
summary_line: 2 schemes
tags:
- Payments
- Stripe
- Hosted
- Software-as-a-Service
- Developer Tools
---
