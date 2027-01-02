---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: clarigrid.energy
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 19 05:49:09 2027 GMT
  host: clarigrid.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 11:57:59 2027 GMT
  host: www.clarigrid.energy
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Clarigrid Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clarigrid, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC absent.'
provider_name: Clarigrid
provider_slug: clarigrid-energy
slug: clarigrid-energy-domain-security
source_filename: clarigrid-energy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: clarigrid.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:49:09 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.clarigrid.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:57:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: clarigrid.energy\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clarigrid-energy/security/clarigrid-energy-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Energy Data
- Datasets
- Python SDK
- Electricity Prices
- Weather
- Climate
- Emissions
---
