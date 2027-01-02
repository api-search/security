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
  domain: co2.co.jp
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  7 08:07:50 2027 GMT
  host: www.co2.co.jp
  hsts: true
  hsts_max_age: 0
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Co2recyclingresearchinstitute Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Co2recyclingresearchinstitute, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Co2recyclingresearchinstitute
provider_slug: co2recyclingresearchinstitute
slug: co2recyclingresearchinstitute-domain-security
source_filename: co2recyclingresearchinstitute-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.co2.co.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:07:50 2027 GMT\n  hsts: true\n  hsts_max_age: 0\ndomains:\n- domain: co2.co.jp\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/co2recyclingresearchinstitute/security/co2recyclingresearchinstitute-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Alternative Protein
- Carbon Recycling
- Sustainable Food
- Tokyo
---
