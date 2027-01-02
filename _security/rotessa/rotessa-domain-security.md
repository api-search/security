---
api_specs:
- filename: rotessa-customers-api-openapi.yml
  format: yaml
  label: Rotessa Customers API
  slug: rotessa-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotessa/openapi/rotessa-customers-api-openapi.yml
- filename: rotessa-transaction-report-api-openapi.yml
  format: yaml
  label: Rotessa Transaction Report API
  slug: rotessa-transaction-report-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotessa/openapi/rotessa-transaction-report-api-openapi.yml
- filename: rotessa-transaction-schedules-api-openapi.yml
  format: yaml
  label: Rotessa Transaction Schedules API
  slug: rotessa-transaction-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rotessa/openapi/rotessa-transaction-schedules-api-openapi.yml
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
  domain: rotessa.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  5 07:32:32 2027 GMT
  host: rotessa.com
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
- cert_expires: Feb  5 07:32:32 2027 GMT
  host: api.rotessa.com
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
- cert_expires: Feb  5 07:32:32 2027 GMT
  host: sandbox-api.rotessa.com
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
name: Rotessa Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rotessa, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Rotessa
provider_slug: rotessa
slug: rotessa-domain-security
source_filename: rotessa-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: rotessa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:32:32 2027 GMT\n  hsts: false\n- host: api.rotessa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:32:32 2027 GMT\n  hsts: null\n- host: sandbox-api.rotessa.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 07:32:32 2027 GMT\n  hsts: null\ndomains:\n- domain: rotessa.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 6\n  null_mx: false\n  mta_sts: false\n\
  \  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rotessa/security/rotessa-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Payments
- Canada
- Pre-Authorized Debit
- ACH
- Account-to-Account
- Bank Payments
- Recurring Payments
- Subscription
- Direct Debit
- Money Movement
- Open Banking
---
