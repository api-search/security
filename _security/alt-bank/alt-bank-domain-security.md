---
api_specs:
- filename: alt-bank-underwriting-api-openapi.yml
  format: yaml
  label: Alt Bank Underwriting API
  slug: alt-bank-underwriting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alt-bank/openapi/alt-bank-underwriting-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: alt.bank
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: altbank.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- host: alt.bank
  https: false
  https_record:
    present: false
- cert_expires: Jun  2 08:41:20 2027 GMT
  host: developers.altbank.ai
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
- cert_expires: Feb 11 11:45:33 2027 GMT
  host: guard.altbank.ai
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
name: Alt Bank Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Alt Bank, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Alt Bank
provider_slug: alt-bank
slug: alt-bank-domain-security
source_filename: alt-bank-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: alt.bank\n  https_record:\n    present: false\n  https: false\n- host: developers.altbank.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 08:41:20 2027 GMT\n  hsts: false\n- host: guard.altbank.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 11:45:33 2027 GMT\n  hsts: null\ndomains:\n- domain: alt.bank\n  dnssec: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: altbank.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all:\
  \ -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/alt-bank/security/alt-bank-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Fintech
- Banking
- Credit
- Underwriting
- Credit Cards
- Payments
- KYC
- Risk Management
- Brazil
- Financial Inclusion
- Banking as a Service
---
