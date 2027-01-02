---
api_specs:
- filename: truv-admin-api-openapi.yml
  format: yaml
  label: Truv Admin API
  slug: truv-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-admin-api-openapi.yml
- filename: truv-banking-api-openapi.yml
  format: yaml
  label: Truv Banking API
  slug: truv-banking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-banking-api-openapi.yml
- filename: truv-bridge-tokens-api-openapi.yml
  format: yaml
  label: Truv Bridge Tokens API
  slug: truv-bridge-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-bridge-tokens-api-openapi.yml
- filename: truv-companies-providers-api-openapi.yml
  format: yaml
  label: Truv Companies & Providers API
  slug: truv-companies-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-companies-providers-api-openapi.yml
- filename: truv-direct-deposit-api-openapi.yml
  format: yaml
  label: Truv Direct Deposit API
  slug: truv-direct-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-direct-deposit-api-openapi.yml
- filename: truv-employment-api-openapi.yml
  format: yaml
  label: Truv Employment API
  slug: truv-employment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-employment-api-openapi.yml
- filename: truv-identity-api-openapi.yml
  format: yaml
  label: Truv Identity API
  slug: truv-identity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-identity-api-openapi.yml
- filename: truv-income-api-openapi.yml
  format: yaml
  label: Truv Income API
  slug: truv-income-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-income-api-openapi.yml
- filename: truv-insurance-api-openapi.yml
  format: yaml
  label: Truv Insurance API
  slug: truv-insurance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-insurance-api-openapi.yml
- filename: truv-links-api-openapi.yml
  format: yaml
  label: Truv Links API
  slug: truv-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-links-api-openapi.yml
- filename: truv-orders-api-openapi.yml
  format: yaml
  label: Truv Orders API
  slug: truv-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-orders-api-openapi.yml
- filename: truv-pay-statements-api-openapi.yml
  format: yaml
  label: Truv Pay Statements API
  slug: truv-pay-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-pay-statements-api-openapi.yml
- filename: truv-payroll-shifts-api-openapi.yml
  format: yaml
  label: Truv Payroll & Shifts API
  slug: truv-payroll-shifts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-payroll-shifts-api-openapi.yml
- filename: truv-pll-api-openapi.yml
  format: yaml
  label: Truv PLL API
  slug: truv-pll-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-pll-api-openapi.yml
- filename: truv-scoring-api-openapi.yml
  format: yaml
  label: Truv Scoring API
  slug: truv-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-scoring-api-openapi.yml
- filename: truv-tasks-api-openapi.yml
  format: yaml
  label: Truv Tasks API
  slug: truv-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-tasks-api-openapi.yml
- filename: truv-tax-api-openapi.yml
  format: yaml
  label: Truv Tax API
  slug: truv-tax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-tax-api-openapi.yml
- filename: truv-templates-api-openapi.yml
  format: yaml
  label: Truv Templates API
  slug: truv-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-templates-api-openapi.yml
- filename: truv-users-api-openapi.yml
  format: yaml
  label: Truv Users API
  slug: truv-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-users-api-openapi.yml
- filename: truv-webhooks-api-openapi.yml
  format: yaml
  label: Truv Webhooks API
  slug: truv-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truv/openapi/truv-webhooks-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: truv.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
  - notion
hosts:
- cert_expires: Jun 19 18:39:50 2027 GMT
  host: truv.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 19 11:33:30 2027 GMT
  host: docs.truv.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 26 23:59:59 2027 GMT
  host: prod.truv.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Truv Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Truv, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Truv
provider_slug: truv
slug: truv-domain-security
source_filename: truv-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: truv.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 19 18:39:50 2027 GMT\n  hsts: false\n- host: docs.truv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 11:33:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: prod.truv.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: truv.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/truv/security/truv-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Income Verification
- Employment Verification
- Payroll
- Direct Deposit
- Consumer-Permissioned Data
- Fintech
---
