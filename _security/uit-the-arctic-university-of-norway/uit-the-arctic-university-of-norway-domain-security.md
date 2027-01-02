---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: uit.no
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 14 07:44:55 2027 GMT
  host: uit.no
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: UiT The Arctic University of Norway Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for UiT The Arctic University of Norway, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: UiT The Arctic University of Norway
provider_slug: uit-the-arctic-university-of-norway
slug: uit-the-arctic-university-of-norway-domain-security
source_filename: uit-the-arctic-university-of-norway-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: uit.no\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 14 07:44:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: uit.no\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/uit-the-arctic-university-of-norway/security/uit-the-arctic-university-of-norway-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Education
- Research
- Norway
- Arctic
- University
- Company
---
