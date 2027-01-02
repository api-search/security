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
  domain: havenconnect.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - twilio
hosts:
- cert_expires: Feb 13 02:50:42 2027 GMT
  host: havenconnect.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Haven Connect Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Haven Connect, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Haven Connect
provider_slug: haven-connect
slug: haven-connect-domain-security
source_filename: haven-connect-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: havenconnect.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 02:50:42 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: havenconnect.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  - microsoft\n  - twilio\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/haven-connect/security/haven-connect-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Affordable Housing
- Property Management
- PropTech
- Real Estate
- Housing
- Waitlist Management
- Software-as-a-Service
---
