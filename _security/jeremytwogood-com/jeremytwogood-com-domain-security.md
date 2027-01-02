---
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: jeremytwogood.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 05:31:23 2027 GMT
  host: jeremytwogood.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 16 05:16:29 2027 GMT
  host: www.jeremytwogood.com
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
name: Jeremy Twogood Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jeremy Twogood, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Jeremy Twogood
provider_slug: jeremytwogood-com
slug: jeremytwogood-com-domain-security
source_filename: jeremytwogood-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jeremytwogood.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 05:31:23 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.jeremytwogood.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 16 05:16:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: jeremytwogood.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: false\n  txt_verifications: []\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jeremytwogood-com/security/jeremytwogood-com-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Company
- Multimedia
- Video Editing
- AI Tools
- Toronto
---
