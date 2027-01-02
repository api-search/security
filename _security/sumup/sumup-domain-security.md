---
api_specs:
- filename: sumup-checkouts-api-openapi.yml
  format: yaml
  label: SumUp Checkouts API
  slug: sumup-checkouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-checkouts-api-openapi.yml
- filename: sumup-customers-api-openapi.yml
  format: yaml
  label: SumUp Customers API
  slug: sumup-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-customers-api-openapi.yml
- filename: sumup-members-api-openapi.yml
  format: yaml
  label: SumUp Members API
  slug: sumup-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-members-api-openapi.yml
- filename: sumup-memberships-api-openapi.yml
  format: yaml
  label: SumUp Memberships API
  slug: sumup-memberships-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-memberships-api-openapi.yml
- filename: sumup-merchants-api-openapi.yml
  format: yaml
  label: SumUp Merchants API
  slug: sumup-merchants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-merchants-api-openapi.yml
- filename: sumup-payouts-api-openapi.yml
  format: yaml
  label: SumUp Payouts API
  slug: sumup-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-payouts-api-openapi.yml
- filename: sumup-readers-api-openapi.yml
  format: yaml
  label: SumUp Readers API
  slug: sumup-readers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-readers-api-openapi.yml
- filename: sumup-receipts-api-openapi.yml
  format: yaml
  label: SumUp Receipts API
  slug: sumup-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-receipts-api-openapi.yml
- filename: sumup-roles-api-openapi.yml
  format: yaml
  label: SumUp Roles API
  slug: sumup-roles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-roles-api-openapi.yml
- filename: sumup-transactions-api-openapi.yml
  format: yaml
  label: SumUp Transactions API
  slug: sumup-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sumup/openapi/sumup-transactions-api-openapi.yml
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
  domain: sumup.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - notion
  - openai
hosts:
- cert_expires: Jan 29 19:28:29 2027 GMT
  host: sumup.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  4 21:25:16 2027 GMT
  host: developer.sumup.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  8 14:07:59 2027 GMT
  host: api.sumup.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SumUp Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SumUp, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: SumUp
provider_slug: sumup
slug: sumup-domain-security
source_filename: sumup-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sumup.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 19:28:29 2027 GMT\n  hsts: null\n- host: developer.sumup.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  4 21:25:16 2027 GMT\n  hsts: false\n- host: api.sumup.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:07:59 2027 GMT\n  hsts: null\ndomains:\n- domain: sumup.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sumup/security/sumup-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Point-of-Sale
- Card Reader
- Checkout
- Fintech
- Mobile Payments
- Online Payments
- Loyalty
- Rewards
- Customer Engagement
- Marketing
- Small Business
- Loyalty & Incentives
---
