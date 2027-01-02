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
  domain: apexfintechsolutions.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - google
  - microsoft
  - miro
  - openai
  - postman
  - slack
hosts:
- cert_expires: Jan 22 23:36:50 2027 GMT
  host: apexfintechsolutions.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Apex Fintech Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Apex Fintech Solutions, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Apex Fintech Solutions
provider_slug: apex-fintech-solutions
slug: apex-fintech-solutions-domain-security
source_filename: apex-fintech-solutions-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: apexfintechsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:36:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: apexfintechsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  - slack\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/apex-fintech-solutions/security/apex-fintech-solutions-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Fintech
- WealthTech
- Cloud
- Platform
---
