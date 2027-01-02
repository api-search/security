---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kaminashi.jp
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - hubspot
hosts:
- cert_expires: Jan 24 05:39:31 2027 GMT
  host: kaminashi.jp
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Ulysses (Kaminashi) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Ulysses (Kaminashi), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Ulysses (Kaminashi)
provider_slug: ulysses
slug: ulysses-domain-security
source_filename: ulysses-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaminashi.jp\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 05:39:31 2027 GMT\n  hsts: false\ndomains:\n- domain: kaminashi.jp\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - facebook\n  - google\n  - hubspot\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ulysses/security/ulysses-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Software-as-a-Service
- Frontline Operations
- Manufacturing
- Food Safety
- CMMS
- Training
- Deskless Workforce
- Japan
---
