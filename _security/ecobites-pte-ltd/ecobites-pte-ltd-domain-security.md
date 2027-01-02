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
  domain: recrec.vn
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  7 11:30:16 2027 GMT
  host: www.recrec.vn
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Rec Rec Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rec Rec, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Rec Rec
provider_slug: ecobites-pte-ltd
slug: ecobites-pte-ltd-domain-security
source_filename: ecobites-pte-ltd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.recrec.vn\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 11:30:16 2027 GMT\n  hsts: false\ndomains:\n- domain: recrec.vn\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ecobites-pte-ltd/security/ecobites-pte-ltd-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Consumer Packaged Goods
- Food and Beverage
- Snacks
- E-Commerce
- Sustainability
- Alternative Protein
- Vietnam
---
