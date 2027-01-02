---
api_specs:
- filename: juspay-customers-api-openapi.yml
  format: yaml
  label: Juspay Customers API
  slug: juspay-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juspay/openapi/juspay-customers-api-openapi.yml
- filename: juspay-orders-api-openapi.yml
  format: yaml
  label: Juspay Orders API
  slug: juspay-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juspay/openapi/juspay-orders-api-openapi.yml
- filename: juspay-refunds-api-openapi.yml
  format: yaml
  label: Juspay Refunds API
  slug: juspay-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juspay/openapi/juspay-refunds-api-openapi.yml
- filename: juspay-session-api-openapi.yml
  format: yaml
  label: Juspay Session API
  slug: juspay-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juspay/openapi/juspay-session-api-openapi.yml
- filename: juspay-transactions-api-openapi.yml
  format: yaml
  label: Juspay Transactions API
  slug: juspay-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/juspay/openapi/juspay-transactions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: juspay.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: juspay.in
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: juspay.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 27 23:59:59 2027 GMT
  host: api.juspay.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 23 23:59:59 2027 GMT
  host: sandbox.juspay.in
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Juspay Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Juspay, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Juspay
provider_slug: juspay
slug: juspay-domain-security
source_filename: juspay-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: juspay.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.juspay.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 27 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: sandbox.juspay.in\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: juspay.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n-\
  \ domain: juspay.in\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/juspay/security/juspay-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Payment Orchestration
- Checkout
- India
- UPI
- Cards
- Payment Gateway
- Fintech
- HyperSDK
- Financial Infrastructure
---
