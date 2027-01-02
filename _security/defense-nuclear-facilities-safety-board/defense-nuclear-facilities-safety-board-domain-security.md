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
  dnssec: true
  dnssec_validated: true
  domain: dnfsb.gov
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Feb 17 14:11:21 2027 GMT
  host: www.dnfsb.gov
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Defense Nuclear Facilities Safety Board Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Defense Nuclear Facilities Safety Board, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Defense Nuclear Facilities Safety Board
provider_slug: defense-nuclear-facilities-safety-board
slug: defense-nuclear-facilities-safety-board-domain-security
source_filename: defense-nuclear-facilities-safety-board-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dnfsb.gov\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 14:11:21 2027 GMT\n  hsts: null\ndomains:\n- domain: dnfsb.gov\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/defense-nuclear-facilities-safety-board/security/defense-nuclear-facilities-safety-board-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Defense
- DNFSB
- Energy
- Federal Government
- Health
- Independent Agency
- Nuclear
- Safety
---
