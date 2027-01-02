---
anonymous_access: false
api_key_in: []
auth_types: []
description: ''
kind: authentication
layout: security
mechanism_count: 1
method: searched
name: Revenir Authentication
name_suffix: Authentication
oauth_flows: []
overview: Revenir declares 1 security scheme(s) across its OpenAPI definitions.
provider_name: Revenir
provider_slug: revenir
scheme_count: 1
schemes:
- description: '"We implement mutual authentication at a customer level, to protect customer data. We provide unique certificates, creating strong authentication procedures throughout our processes."'
  evidence: https://www.revenir.ai/data-security-compliance/
  name: customer certificate mutual authentication
  type: mutualTLS
slug: revenir-authentication
source_filename: revenir-authentication.yml
source_heading: Authentication Profile
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: searched\nsource: https://www.revenir.ai/data-security-compliance/\ndocs: https://www.revenir.ai/data-security-compliance/\nschemes:\n- type: mutualTLS\n  name: customer certificate mutual authentication\n  description: >-\n    \"We implement mutual authentication at a customer level, to protect customer data. We provide\n    unique certificates, creating strong authentication procedures throughout our processes.\"\n  evidence: https://www.revenir.ai/data-security-compliance/\nsummary: >-\n  Revenir's Data Security & Compliance page states customer-level mutual authentication using\n  unique certificates issued by Revenir. The API reference itself is login-gated, so header-level\n  details (API keys, OAuth) are not publicly documented.\n"
source_yaml_url: https://artifacts.apis.io/revenir/authentication/revenir-authentication.yml
summary_line: 1 scheme
tags:
- Company
- Fintech
- VAT Refunds
- Tax
- Banking
- Payments
- Travel
---
