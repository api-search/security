---
api_specs:
- filename: debitura-customer-api-openapi.yml
  format: yaml
  label: Debitura Customer API
  slug: debitura-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitura/openapi/debitura-customer-api-openapi.yml
- filename: debitura-referral-partner-api-openapi.yml
  format: yaml
  label: Debitura Referral Partner API
  slug: debitura-referral-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitura/openapi/debitura-referral-partner-api-openapi.yml
- filename: debitura-collection-partner-api-openapi.yml
  format: yaml
  label: Debitura Collection Partner API
  slug: debitura-collection-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/debitura/openapi/debitura-collection-partner-api-openapi.yml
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
  domain: debitura.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - postman
  - stripe
hosts:
- cert_expires: Feb  8 21:15:01 2027 GMT
  host: debitura.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 23:59:59 2027 GMT
  host: docs.debitura.com
  hsts: true
  hsts_max_age: 10886400
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  5 18:07:12 2027 GMT
  host: customer-api.debitura.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Debitura Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Debitura, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Debitura
provider_slug: debitura
slug: debitura-domain-security
source_filename: debitura-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: debitura.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 21:15:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.debitura.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 10886400\n- host: customer-api.debitura.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 18:07:12 2027 GMT\n  hsts: null\ndomains:\n- domain: debitura.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  - postman\n  - stripe\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/debitura/security/debitura-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Debt Collection
- Accounts Receivable
- Debt Recovery
- Fintech
- Payments
- Invoicing
- Webhook
---
