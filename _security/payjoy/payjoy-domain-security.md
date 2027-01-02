---
api_specs:
- filename: payjoy-carts-api-openapi.yml
  format: yaml
  label: PayJoy Carts API
  slug: payjoy-carts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjoy/openapi/payjoy-carts-api-openapi.yml
- filename: payjoy-down-payments-api-openapi.yml
  format: yaml
  label: PayJoy Down Payments API
  slug: payjoy-down-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjoy/openapi/payjoy-down-payments-api-openapi.yml
- filename: payjoy-merchants-api-openapi.yml
  format: yaml
  label: PayJoy Merchants API
  slug: payjoy-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjoy/openapi/payjoy-merchants-api-openapi.yml
- filename: payjoy-reconciliation-api-openapi.yml
  format: yaml
  label: PayJoy Reconciliation API
  slug: payjoy-reconciliation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjoy/openapi/payjoy-reconciliation-api-openapi.yml
- filename: payjoy-repayments-api-openapi.yml
  format: yaml
  label: PayJoy Repayments API
  slug: payjoy-repayments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjoy/openapi/payjoy-repayments-api-openapi.yml
- filename: payjoy-salesclerks-api-openapi.yml
  format: yaml
  label: PayJoy SalesClerks API
  slug: payjoy-salesclerks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjoy/openapi/payjoy-salesclerks-api-openapi.yml
- filename: payjoy-status-api-openapi.yml
  format: yaml
  label: PayJoy Status API
  slug: payjoy-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjoy/openapi/payjoy-status-api-openapi.yml
- filename: payjoy-vouchers-api-openapi.yml
  format: yaml
  label: PayJoy Vouchers API
  slug: payjoy-vouchers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjoy/openapi/payjoy-vouchers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: payjoy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - docusign
  - google
  - openai
  - postman
  - slack
  - twilio
hosts:
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: www.payjoy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 12 05:49:23 2027 GMT
  host: developers.payjoy.com
  hsts: true
  hsts_max_age: 31536000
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
- cert_expires: Feb  8 23:59:59 2027 GMT
  host: payjoy.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: PayJoy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for PayJoy, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: PayJoy
provider_slug: payjoy
slug: payjoy-domain-security
source_filename: payjoy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.payjoy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: false\n- host: developers.payjoy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:49:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: payjoy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: payjoy.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - docusign\n  - google\n  - openai\n  - postman\n  - slack\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n\
  \  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/payjoy/security/payjoy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Payments
- Lending
- Buy Now Pay Later
- Point-of-Sale
- Emerging Markets
- Financial Inclusion
- Partner API
---
