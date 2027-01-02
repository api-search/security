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
  dnssec: false
  dnssec_validated: false
  domain: bt.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  4 23:59:59 2027 GMT
  host: www.bt.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 23:59:59 2027 GMT
  host: developer.bt.com
  hsts: true
  hsts_max_age: 31557600
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: BT Group Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BT Group, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=reject).'
provider_name: BT Group
provider_slug: bt-com
slug: bt-com-domain-security
source_filename: bt-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.bt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.bt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31557600\ndomains:\n- domain: bt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/bt-com/security/bt-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Telecommunications
- Mobile Network
- Broadband
- Fibre
- Wholesale
- Network Identity
- SIM Swap
- Direct Carrier Billing
- Premium SMS
- Crediting
- Fraud Prevention
- Digital Identity
- Voice
- Ethernet
- Address Management
- Appointment Management
- Quote Management
- IMEI
- Rail
- Location Insights
- Travel
- Openreach
- EE
- Plusnet
- United Kingdom
- CAMARA
- Open Gateway
---
