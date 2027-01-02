---
api_specs:
- filename: qiwi-partner-api-openapi.yml
  format: yaml
  label: Qiwi Partner API
  slug: qiwi-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/qiwi/openapi/qiwi-partner-api-openapi.yml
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
  domain: qiwi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: May  6 07:51:05 2027 GMT
  host: developer.qiwi.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 07:51:05 2027 GMT
  host: qiwi.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  6 07:51:05 2027 GMT
  host: api.qiwi.com
  hsts: true
  hsts_max_age: 15724800
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Qiwi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Qiwi, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Qiwi
provider_slug: qiwi
slug: qiwi-domain-security
source_filename: qiwi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: developer.qiwi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 07:51:05 2027 GMT\n  hsts: false\n- host: qiwi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 07:51:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\n- host: api.qiwi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 07:51:05 2027 GMT\n  hsts: true\n  hsts_max_age: 15724800\ndomains:\n- domain: qiwi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/qiwi/security/qiwi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Payments
- Wallets
- Payouts
- Fintech
- Banking
---
