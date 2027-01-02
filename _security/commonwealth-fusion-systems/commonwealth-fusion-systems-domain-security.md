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
  dnssec_validated: false
  domain: cfs.energy
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Apr 15 12:50:55 2027 GMT
  host: cfs.energy
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Commonwealth Fusion Systems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Commonwealth Fusion Systems, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=reject).'
provider_name: Commonwealth Fusion Systems
provider_slug: commonwealth-fusion-systems
slug: commonwealth-fusion-systems-domain-security
source_filename: commonwealth-fusion-systems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: cfs.energy\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 15 12:50:55 2027 GMT\n  hsts: false\ndomains:\n- domain: cfs.energy\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/commonwealth-fusion-systems/security/commonwealth-fusion-systems-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Fusion Energy
- Tokamak
- SPARC
- Arc
- HTS Magnets
- High-Temperature Superconductors
- REBCO
- Clean Energy
- MIT
- Devens
- Chesterfield County
- Dominion Energy
---
