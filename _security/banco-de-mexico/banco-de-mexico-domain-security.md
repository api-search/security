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
  domain: banxico.org.mx
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - adobe
  - cisco
  - google
  - microsoft
hosts:
- cert_expires: Mar 24 18:59:45 2027 GMT
  host: www.banxico.org.mx
  hsts: true
  hsts_max_age: 480
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Banco de Mexico Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Banco de Mexico, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Banco de Mexico
provider_slug: banco-de-mexico
slug: banco-de-mexico-domain-security
source_filename: banco-de-mexico-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.banxico.org.mx\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 24 18:59:45 2027 GMT\n  hsts: true\n  hsts_max_age: 480\ndomains:\n- domain: banxico.org.mx\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - adobe\n  - cisco\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/banco-de-mexico/security/banco-de-mexico-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Finance
- Central Bank
- Mexico
- Economic Data
- Payments
---
