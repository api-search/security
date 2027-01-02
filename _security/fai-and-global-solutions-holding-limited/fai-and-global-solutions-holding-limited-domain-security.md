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
  domain: fai.sa
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 06:31:14 2027 GMT
  host: fai.sa
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FAI & GLOBAL SOLUTIONS HOLDING LIMITED Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FAI & GLOBAL SOLUTIONS HOLDING LIMITED, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: FAI & GLOBAL SOLUTIONS HOLDING LIMITED
provider_slug: fai-and-global-solutions-holding-limited
slug: fai-and-global-solutions-holding-limited-domain-security
source_filename: fai-and-global-solutions-holding-limited-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fai.sa\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 06:31:14 2027 GMT\n  hsts: null\ndomains:\n- domain: fai.sa\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fai-and-global-solutions-holding-limited/security/fai-and-global-solutions-holding-limited-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Holding Company
- Saudi Arabia
- Middle East
- 500 Global
---
