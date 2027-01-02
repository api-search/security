---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trl11.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  7 06:12:16 2027 GMT
  host: trl11.com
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
name: TRL11 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for TRL11, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: TRL11
provider_slug: trl11
slug: trl11-domain-security
source_filename: trl11-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: trl11.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 06:12:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trl11.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trl11/security/trl11-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Space Technology
- Visual Intelligence
- Satellite Imaging
- Full-Motion Video
- Edge Processing
- Rendezvous and Proximity Operations
- Space Domain Awareness
- Defense
- Aerospace
---
