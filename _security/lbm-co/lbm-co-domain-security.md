---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uslbm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 12 05:30:27 2027 GMT
  host: uslbm.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jan 29 18:56:24 2027 GMT
  host: dev.uslbm.com
  hsts: true
  hsts_max_age: 86400
  https: true
  https_record:
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: US LBM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for US LBM, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: US LBM
provider_slug: lbm-co
slug: lbm-co-domain-security
source_filename: lbm-co-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uslbm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 05:30:27 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\n- host: dev.uslbm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 18:56:24 2027 GMT\n  hsts: true\n  hsts_max_age: 86400\ndomains:\n- domain: uslbm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lbm-co/security/lbm-co-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Building Materials Distribution
- Specialty Building Materials
- Home Builders
- Contractors
---
