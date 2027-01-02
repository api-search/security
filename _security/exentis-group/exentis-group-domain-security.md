---
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: exentis-group.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: none
  tls_rpt: false
  txt_verifications:
  - microsoft
hosts:
- cert_expires: Jan 11 03:22:20 2027 GMT
  host: www.exentis-group.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Exentis Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exentis Group, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Exentis Group
provider_slug: exentis-group
slug: exentis-group-domain-security
source_filename: exentis-group-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.exentis-group.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 03:22:20 2027 GMT\n  hsts: false\ndomains:\n- domain: exentis-group.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: none\n  txt_verifications:\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exentis-group/security/exentis-group-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- 3D Printing
- Industrial Manufacturing
- Advanced Materials
- Technical Ceramics
- Metals
- Pharmaceutical Manufacturing
- New Energy
- Switzerland
- Hardware
---
