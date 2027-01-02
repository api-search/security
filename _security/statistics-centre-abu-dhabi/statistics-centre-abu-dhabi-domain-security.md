---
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
  domain: scad.ae
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jun 10 08:42:56 2027 GMT
  host: www.scad.ae
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Statistics Centre - Abu Dhabi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Statistics Centre - Abu Dhabi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Statistics Centre - Abu Dhabi
provider_slug: statistics-centre-abu-dhabi
slug: statistics-centre-abu-dhabi-domain-security
source_filename: statistics-centre-abu-dhabi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.scad.ae\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 08:42:56 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: scad.ae\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/statistics-centre-abu-dhabi/security/statistics-centre-abu-dhabi-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Statistics
- Government
- Data
- Abu Dhabi
---
