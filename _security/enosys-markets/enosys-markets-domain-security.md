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
  domain: enosys.global
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 13 14:24:13 2027 GMT
  host: www.enosys.global
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 13 03:28:30 2027 GMT
  host: enosys.global
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Enosys Markets Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Enosys Markets, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Enosys Markets
provider_slug: enosys-markets
slug: enosys-markets-domain-security
source_filename: enosys-markets-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.enosys.global\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 14:24:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: enosys.global\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 13 03:28:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: enosys.global\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/enosys-markets/security/enosys-markets-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- DeFi
- Blockchain
- Decentralized Exchange
- Flare Network
- Smart Contracts
- Cryptocurrency
- Web3
- Lending
---
